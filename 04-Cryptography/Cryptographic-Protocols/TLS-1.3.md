---
title: TLS 1.3 at Message Level
aliases:
  - TLS 1.3 Deep Dive
  - RFC 9846
tags:
  - cryptography
  - protocols
  - tls
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# TLS 1.3 at Message Level

> [!info]+ Key idea
>
> TLS 1.3 builds a secure channel in two round trips (or one with resumption) by exchanging key shares, deriving a ladder of HKDF secrets, authenticating with a transcript signature, and confirming with Finished MACs. Every message after ServerHello is encrypted with keys derived from the fresh exchange.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Scope

This is the central note of Module 5. [[TLS]] explains the general protocol and its deployment; this note explains the cryptography message by message. Related notes cover individual pieces in more depth: [[ClientHello]], [[ServerHello]], [[Key-Share]], [[Certificate-Exchange]], [[Certificate-Verification]], [[Finished-Messages]], [[HKDF-in-TLS]], and [[AEAD-in-TLS]].

---

## 2. The Three Phases

RFC 9846 divides the handshake into three phases.

1. Key exchange. ClientHello and ServerHello establish shared secrets and select algorithms. Everything after this phase is encrypted.
2. Server parameters. EncryptedExtensions and optional CertificateRequest communicate settings that were not needed to determine the keys.
3. Authentication. Certificate, CertificateVerify, and Finished authenticate the server and optionally the client, and provide key confirmation.

The full certificate-based handshake is shown below. Curly braces mark messages protected with handshake traffic keys. Square brackets mark application data protected with application traffic keys.

```mermaid
sequenceDiagram
    participant C as "Client"
    participant S as "Server"
    C->>S: "ClientHello: legacy_version random cipher_suites extensions with supported_versions and key_share"
    S->>C: "ServerHello: random cipher_suite extensions with supported_versions and key_share"
    Note over C,S: "Derive early secret handshake secret and handshake traffic secrets"
    S->>C: "EncryptedExtensions: extensions not needed for key establishment"
    S->>C: "CertificateRequest: optional request for client certificate"
    S->>C: "Certificate: server certificate chain"
    S->>C: "CertificateVerify: signature over transcript"
    S->>C: "Finished: HMAC over transcript"
    Note over C,S: "Derive master secret and application traffic secrets"
    C->>S: "Certificate: optional client chain"
    C->>S: "CertificateVerify: optional client signature"
    C->>S: "Finished: HMAC over transcript"
    C->>S: "Application Data"
    S->>C: "Application Data"
```

Notice that the server sends its Finished before the client sends its authentication messages. RFC 9846 explicitly notes that application data sent by the server at that point goes to a peer that has not yet authenticated itself, if client authentication is in use.

---

## 3. ClientHello: Offering Capabilities

The client begins with a ClientHello containing:

- a 32-byte random value, used for freshness and the key schedule;
- a list of cipher suites, each naming an AEAD algorithm and a hash;
- a list of legacy compression methods, normally just null;
- extensions, most importantly supported_versions, key_share, supported_groups, signature_algorithms, and psk_key_exchange_modes.

The key_share extension contains one or more KeyShareEntry structures, each with a named group and an ephemeral public key. The client typically sends a share for X25519 and possibly for P-256. It does not send shares for every supported group, to avoid wasting bytes and revealing too much.

The transcript hash at this point covers the exact ClientHello bytes, including type and length headers. From it the client can already derive the client_early_traffic_secret if it is offering a PSK.

Details are in [[ClientHello]] and [[Key-Share]].

---

## 4. ServerHello: Choosing Parameters

The server selects a cipher suite, a version, and a key share in the same group as one of the client's shares. It responds with:

- a 32-byte ServerHello.random;
- the selected cipher_suite;
- a supported_versions extension containing `0x0304`;
- a key_share extension containing the server's ephemeral public key in the chosen group;
- optionally a pre_shared_key extension selecting an offered PSK.

If the server cannot accept any of the client's key shares, it sends HelloRetryRequest instead of ServerHello, naming an acceptable group. The client sends a second ClientHello with a matching share. The transcript is not reset; it includes both ClientHellos and the HelloRetryRequest, with a synthetic message_hash standing in for the first ClientHello. See [[ServerHello]] and [[TLS-Handshake]].

---

## 5. The Key Schedule

### 5.1 Extract and Expand

HKDF has two operations. HKDF-Extract takes a salt and input keying material and produces a pseudorandom key:

$$
\text{HKDF-Extract}(\text{salt}, \text{IKM}) =
\text{HMAC}(\text{salt}, \text{IKM})
$$

HKDF-Expand takes a pseudorandom key and context information and produces output of the requested length. TLS 1.3 wraps it with a labelled form:

$$
\text{HKDF-Expand-Label}(S, L, C, n) =
\text{HKDF-Expand}(S, \text{HkdfLabel}, n)
$$

where the HkdfLabel structure contains a two-byte length, the label string prefixed with `"tls13 "`, and the context. A convenient shorthand is:

$$
\text{Derive-Secret}(S, L, M) =
\text{HKDF-Expand-Label}(S, L, \text{Hash}(M), \text{Hash.length})
$$

### 5.2 The Three Extracts

The schedule combines two input secrets, the PSK and the (EC)DHE shared secret. Zero means Hash.length zero bytes.

$$
\text{Early Secret} = \text{HKDF-Extract}(0, \text{PSK})
$$

$$
\text{Handshake Secret} =
\text{HKDF-Extract}(\text{Derive-Secret}(\text{Early Secret}, \text{''derived''}, ''), \text{DHE})
$$

$$
\text{Master Secret} =
\text{HKDF-Extract}(\text{Derive-Secret}(\text{Handshake Secret}, \text{''derived''}, ''), 0)
$$

If no PSK is in use, the PSK input is a zero string. If no DHE is in use, the DHE input is a zero string. One schedule therefore supports all three TLS 1.3 key exchange modes.

### 5.3 The Derived Secrets

From the early secret:

- binder_key, with label "ext binder" or "res binder", used to authenticate PSK offers;
- client_early_traffic_secret, with label "c e traffic" and the ClientHello transcript;
- early_exporter_master_secret, with label "e exp master".

From the handshake secret:

- client_handshake_traffic_secret, with label "c hs traffic" and transcript through ServerHello;
- server_handshake_traffic_secret, with label "s hs traffic" and the same transcript.

From the master secret:

- client_application_traffic_secret_0, label "c ap traffic", transcript through server Finished;
- server_application_traffic_secret_0, label "s ap traffic", same transcript;
- exporter_master_secret, label "exp master", same transcript;
- resumption_master_secret, label "res master", transcript through client Finished.

Each traffic secret yields a working key and IV:

$$
\text{write\_key} = \text{HKDF-Expand-Label}(S, \text{''key''}, '', \text{key\_length})
$$

$$
\text{write\_iv} = \text{HKDF-Expand-Label}(S, \text{''iv''}, '', \text{iv\_length})
$$

The full derivation and a Python example are in [[HKDF-in-TLS]].

```mermaid
flowchart TD
    PSK["PSK or zeros"] --> E["Early Secret"]
    Z0["zero salt"] --> E
    E --> DH["HKDF-Extract with DHE input"]
    DH --> HS["Handshake Secret"]
    HS --> CHS["c hs traffic"]
    HS --> SHS["s hs traffic"]
    HS --> M["HKDF-Extract with zero input"]
    M --> MS["Master Secret"]
    MS --> CAP["c ap traffic"]
    MS --> SAP["s ap traffic"]
    MS --> EXP["exp master"]
    MS --> RES["res master"]
```

The diagram shows why key separation is automatic. Each output is labelled and bound to a particular transcript range.

---

## 6. EncryptedExtensions and Server Parameters

EncryptedExtensions carries responses to ClientHello extensions that were not needed to choose the cryptographic parameters. Because it is protected with server handshake traffic keys, an observer cannot read it and an active attacker cannot alter it without detection. Examples include ALPN selection and the early_data acknowledgement.

If the server wants client authentication, it sends CertificateRequest before Certificate. This message lists acceptable certificate types, signature algorithms, and certificate authorities. It does not contain the client's certificate. See [[Mutual-TLS]].

---

## 7. Certificate and the Validation Chain

The Certificate message contains the server's certificate chain. Each entry includes the DER-encoded certificate and optional extensions such as OCSP status or a signed certificate timestamp.

```mermaid
flowchart TD
    LEAF["Leaf certificate for example.test"] --> INT["Intermediate CA certificate"]
    INT --> ROOT["Root CA certificate in local trust store"]
    ROOT --> ANCHOR["Trust anchor"]
    LEAF --> CHK1["Check signature of leaf by intermediate"]
    INT --> CHK2["Check signature of intermediate by root"]
    LEAF --> CHK3["Check validity dates and key usage"]
    LEAF --> CHK4["Check hostname against subjectAltName"]
    CHK1 --> OK["Accept public key"]
    CHK2 --> OK
    CHK3 --> OK
    CHK4 --> OK
```

The client must build a chain to a locally trusted root, verify every signature, enforce validity periods and key usage, and match the requested hostname against the subject alternative names. Revocation checking follows local policy. A failure at any step aborts the handshake. RFC 5280 defines the X.509 validation rules; [[Certificate-Verification]] gives the detailed algorithm.

Because the Certificate message is encrypted in TLS 1.3, an observer does not learn the server's identity from the handshake in ordinary deployments. SNI in the ClientHello may still reveal the requested name.

---

## 8. CertificateVerify: Signing the Transcript

CertificateVerify proves possession of the private key corresponding to the certificate. Its signature input is:

```text
64 bytes of 0x20
|| context string, for example "TLS 1.3, server CertificateVerify"
|| 0x00
|| Transcript-Hash(Handshake Context, Certificate)
```

The 64 spaces preserve compatibility with the TLS 1.2 signature padding format. The context string is a domain separator that prevents the same signature from being used in a different protocol or in the opposite role: the client uses "TLS 1.3, client CertificateVerify".

The signed transcript includes ClientHello, ServerHello, EncryptedExtensions, CertificateRequest if present, and Certificate, but not CertificateVerify itself. Because ClientHello and ServerHello contain the key shares, the signature binds the server's identity to this specific ephemeral key exchange. An attacker cannot substitute its own share without invalidating the signature.

Signature algorithms are negotiated through signature_algorithms. TLS 1.3 supports RSASSA-PSS, ECDSA, and EdDSA. Static RSA key transport is gone; RSA is used only for signatures with PSS padding. See [[Certificate-Verification]].

---

## 9. Finished: Key Confirmation

The Finished message is the final authentication step. Each side computes:

$$
\text{finished\_key} =
\text{HKDF-Expand-Label}(\text{base\_key}, \text{''finished''}, '', \text{Hash.length})
$$

$$
\text{verify\_data} =
\text{HMAC}(\text{finished\_key}, \text{Transcript-Hash}(\text{Handshake Context}))
$$

For the server, base_key is server_handshake_traffic_secret and the transcript covers everything through CertificateVerify. For the client, base_key is client_handshake_traffic_secret and the transcript additionally includes the server Finished and any client Certificate and CertificateVerify.

Finished is a MAC, not a signature, because by this point both sides share secret material. It proves three things: the sender derived the same traffic secrets, the sender saw the same transcript, and the sender is the party that authenticated earlier. Full details are in [[Finished-Messages]].

---

## 10. Record Protection and AEAD

After the handshake, application data is protected with AES-GCM, ChaCha20-Poly1305, or AES-CCM. For a record with sequence number $i$:

$$
\text{nonce} = \text{write\_iv} \oplus \text{pad\_to\_iv\_length}(i)
$$

The sequence number is implicit and resets when a new traffic key is installed. The additional data is the record header, comprising the outer content type, the legacy version, and the length. This binds the header to the ciphertext so it cannot be modified.

Inner plaintext contains the real content type followed by the data and optional zero padding, plus a one-byte type indicating whether the final byte is padding. The entire inner plaintext is encrypted and authenticated.

TLS 1.3 requires a key update before the confidentiality limit is reached. RFC 9846 makes this a MUST and clarifies the scope of the limits; it gives $2^{24.5}$ records for AES-GCM and limits the number of permitted KeyUpdate messages. The KeyUpdate message derives the next application traffic secret using the label "traffic upd". See [[AEAD-in-TLS]].

---

## 11. PSK Resumption and 0-RTT

A server can issue a NewSessionTicket after the handshake. The ticket is encrypted with a server-held key and contains a random ticket_nonce. The client derives a PSK from the resumption master secret:

$$
\text{PSK} =
\text{HKDF-Expand-Label}(\text{resumption\_master\_secret},
\text{''resumption''}, \text{ticket\_nonce}, \text{Hash.length})
$$

In a later handshake the client offers the PSK identity and a binder computed with binder_key. The server either accepts it and selects pre_shared_key in ServerHello, or ignores it and performs a full certificate handshake.

```mermaid
sequenceDiagram
    participant C as "Client"
    participant S as "Server"
    C->>S: "ClientHello with pre_shared_key binder optional early_data and key_share"
    Note right of C: "Early Application Data under client_early_traffic_secret"
    S->>C: "ServerHello with pre_shared_key and optional key_share"
    S->>C: "EncryptedExtensions with early_data acknowledgement if accepted"
    S->>C: "Finished"
    C->>S: "EndOfEarlyData if early data was sent"
    C->>S: "Finished"
    C->>S: "Application Data"
    S->>C: "Application Data"
```

In the resumption handshake there is no Certificate or CertificateVerify: the PSK already authenticates the server. If the server also sends a key_share, the handshake gains forward secrecy through PSK-DHE. If it does not, the mode is PSK-only and forward secrecy is lost. RFC 9325 recommends selecting psk_dhe_ke and sending a key_share.

0-RTT data has weaker properties. It is not forward secret and there is no cryptographic non-replay guarantee between connections, because its keys derive only from the PSK and ClientHello. Servers use single-use tickets, ClientHello recording, and freshness checks. Applications should allow it only for idempotent operations. RFC 9325 says applications must avoid 0-RTT unless a specification clarifies when it is safe. See [[Session-Resumption]], [[PSK]], and [[Replay-Protection]].

---

## 12. Downgrade Protection

Two mechanisms in TLS 1.3 defend version negotiation.

- supported_versions makes the real version an extension, and the extension is covered by the transcript hash and therefore by Finished.
- A TLS 1.3-capable server that negotiates TLS 1.2 writes `44 4F 57 4E 47 52 44 01` in the last eight bytes of ServerHello.random; for TLS 1.1 or below it writes `44 4F 57 4E 47 52 44 00`. A TLS 1.3 client that sees one of these values in an older-version reply must abort with illegal_parameter.

The sentinel is signed indirectly in TLS 1.2 through the ServerKeyExchange signature when ephemeral ciphers are used. See [[Downgrade-Attacks]].

---

## 13. Differences from TLS 1.2 in One Table

| Feature | TLS 1.2 | TLS 1.3 |
|---|---|---|
| Key exchange | Static RSA, static DH, or ephemeral | Ephemeral DHE/ECDHE or PSK only |
| Cipher suite | Bundles four algorithms | AEAD plus hash only |
| Key derivation | HMAC-based PRF and key block | HKDF with labelled schedule |
| Handshake privacy | Certificate and extensions in cleartext | Encrypted after ServerHello |
| Version negotiation | legacy_version field | supported_versions extension |
| Server auth messages | Certificate, ServerKeyExchange | CertificateVerify over transcript |
| Finished | PRF over handshake hash | HMAC over transcript hash |
| ChangeCipherSpec | Required | Removed except compatibility |
| Resumption | Session IDs and tickets | PSK with NewSessionTicket |
| Renegotiation | Supported | Removed, replaced by KeyUpdate |
| 0-RTT | Not available | Available with weaker guarantees |
| Signature for RSA | PKCS#1 v1.5 common | RSASSA-PSS |

---

## 14. Observing the Handshake

```bash
openssl s_client -connect localhost:8443 -tls1_3 -msg -state
```

Objective: print the TLS 1.3 handshake messages and protocol state from a local server. Dependencies: OpenSSL 3.x and a local listener with a lab certificate. Expected output includes Client Hello, Server Hello, then encrypted handshake messages that OpenSSL labels as such. Exact labels vary by OpenSSL version. Not executed here.

In Wireshark, filter on `tls.handshake.type` to see the handshake message types. Only ClientHello and ServerHello will be readable; the rest appear encrypted because they are carried in application_data records. To inspect the key schedule, enable TLS key logging in the client and load the secrets into Wireshark. This works only in a lab where you own both endpoints.

---

## 15. Summary

TLS 1.3 is a carefully layered construction. A fresh ephemeral exchange and optional PSK feed a three-stage HKDF schedule. The resulting handshake keys encrypt the authentication messages, the certificate signature binds identity to the exchange, and the Finished MACs confirm that both sides derived identical secrets. Application data then uses AEAD with implicit nonces and periodic key updates. Resumption and 0-RTT trade some properties for speed, and downgrade sentinels plus transcript binding protect negotiation. Each mechanism has a dedicated note in this module.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 8447: IANA Registry Updates for TLS and DTLS](https://www.rfc-editor.org/rfc/rfc8447) — IETF, 2018. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — IETF, 2010. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF, 2008. Accessed 2026-11-24.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-24.
- [NIST SP 800-52 Rev. 2: Guidelines for the Selection, Configuration, and Use of Transport Layer Security Implementations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-52r2.pdf) — NIST, 2019. Accessed 2026-11-24.
