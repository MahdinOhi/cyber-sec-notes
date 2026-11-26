---
title: TLS Architecture
aliases:
  - Transport Layer Security Architecture
  - TLS Protocol Structure
tags:
  - web-security
  - web-fundamentals
  - tls
  - cryptography
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# TLS Architecture

> [!info]+ Key idea
>
> TLS is not one protocol but a small family of sub-protocols layered together. The handshake protocol negotiates algorithms and keys, the record protocol encrypts and frames the data, and alert and change-cipher-spec protocols handle errors and state changes. Understanding these layers explains how a TLS connection moves from a single cleartext message to a stream of protected records.

## 1. Introduction and Fundamentals

Transport Layer Security, abbreviated TLS, is a cryptographic protocol that secures communication over a network. It sits between a transport protocol such as TCP (Transmission Control Protocol) and an application protocol such as HTTP (Hypertext Transfer Protocol). This placement is why TLS is described as a session-layer or transport-layer security protocol.

The goals of TLS are confidentiality (only the two endpoints can read the data), integrity (any change to the data is detected), and authentication (at least the server proves its identity). TLS achieves these goals using a combination of symmetric encryption, asymmetric encryption, and certificates. Symmetric encryption uses one shared secret key for both encryption and decryption; it is fast and used for the bulk data. Asymmetric encryption uses a key pair, a public key that anyone can know and a private key that only the owner knows; it is slower and used during authentication and key exchange.

A helpful mental model is to think of TLS as a machine with two jobs. First, it performs a handshake (a negotiation and proof of identity) that ends with both sides holding the same secret keys. Second, it uses those keys to protect every subsequent message. The architecture separates these jobs into distinct sub-protocols.

The current specification for TLS 1.3 is RFC 8446 from 2018, which is obsoleted as of July 2026 by RFC 9846. Both documents describe version 1.3 of the protocol. Earlier versions are defined in RFC 5246 for TLS 1.2 and RFC 4346 for TLS 1.1. The architectural ideas in this note apply mainly to TLS 1.2 and 1.3, the two versions still considered safe for use.

## 2. The Sub-Protocol Stack

TLS defines four sub-protocols. Each has a specific role, and together they form the complete TLS system.

The handshake protocol negotiates the version, the cipher suite (a named combination of algorithms), and the keys. It also authenticates the server and, optionally, the client. The record protocol takes data from higher layers, fragments it into blocks, compresses it in older versions, applies a message authentication code or authenticated encryption, and encrypts it. The alert protocol carries error messages and warnings, such as a notification that a certificate is unacceptable. The change-cipher-spec protocol, present in TLS 1.2 but removed in TLS 1.3, signals that following records will use the newly negotiated keys.

The following diagram shows how these sub-protocols relate.

```mermaid
flowchart TD
  A["Application data e.g. HTTP"] --> B["TLS Record Protocol"]
  C["Handshake Protocol"] --> B
  D["Alert Protocol"] --> B
  E["Change Cipher Spec TLS 1.2 only"] --> B
  B --> F["TCP connection"]
  F --> G["Network"]
```

In the diagram, application data, handshake messages, alerts, and change-cipher-spec messages all feed into the record protocol. The record protocol is the common carrier; it wraps each type of message into records and encrypts them once keys are available. Below it sits the reliable TCP connection. This design means that after the handshake, even the handshake messages themselves are protected, because they also travel through the record protocol.

## 3. Technical Internals

### 3.1 The Record Protocol

The record protocol divides outgoing data into fragments. Each fragment becomes a TLS record with a header and an encrypted payload. The header contains a content type (which sub-protocol the record carries), the protocol version, and a length field. Older versions also included a sequence number implicitly in the calculation.

In TLS 1.2, a record typically uses a MAC-then-encrypt construction. A message authentication code, abbreviated MAC, is a short value computed from the data and a secret key; it lets the receiver detect tampering. The sender appends a MAC, then encrypts the combination with a symmetric cipher such as AES (Advanced Encryption Standard) in CBC (Cipher Block Chaining) mode. This construction had weaknesses, which is why TLS 1.3 moved to AEAD (Authenticated Encryption with Associated Data) ciphers such as AES-GCM and ChaCha20-Poly1305. AEAD combines encryption and integrity checking in one step and is safer.

In TLS 1.3, every record after the handshake uses AEAD with an explicit sequence number. The receiver checks the authentication tag before decrypting, so forged records are rejected immediately.

### 3.2 Cipher Suites

A cipher suite is a named bundle of algorithms. In TLS 1.2 a suite name such as `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` encodes four choices. `ECDHE` is the key exchange algorithm, Elliptic Curve Diffie-Hellman Ephemeral. `RSA` is the authentication algorithm, meaning the server's certificate contains an RSA public key. `AES_128_GCM` is the symmetric cipher and mode. `SHA256` is the hash used for the pseudorandom function and integrity.

In TLS 1.3 the suite name is simpler because key exchange and authentication are negotiated separately in extensions. Names such as `TLS_AES_128_GCM_SHA256` carry only the AEAD cipher and the hash. This separation reduced the number of suites and removed weak combinations.

### 3.3 Key Derivation

The handshake produces a master secret from shared values. From that master secret, the two sides derive a set of traffic keys using a key derivation function, abbreviated KDF, a mathematical routine that stretches one secret into several. Separate keys are used for each direction and for each sub-protocol so that the same key is never reused for two purposes. In TLS 1.3 the derivation uses HKDF (HMAC-based Extract-and-Expand Key Derivation Function), defined in RFC 5869.

### 3.4 Session State and Resumption

A full handshake is expensive. Session resumption lets a returning client reuse previously negotiated parameters. TLS 1.2 supported session identifiers and session tickets. TLS 1.3 replaced these with a pre-shared key, abbreviated PSK, mechanism combined with a ticket. Resumption reduces a handshake from two round trips to one, or to zero round trips in the special 0-RTT mode. Zero round trips carries a risk: the early data is not replay-protected by default, so applications must avoid placing sensitive, non-idempotent operations in it.

## 4. Security Analysis

### 4.1 Trust Boundaries

TLS creates a protected channel between two endpoints. The trust boundary sits at the endpoint, not in the network. The client trusts that the server named in the certificate is the genuine server, provided the certificate chains to a trusted authority and the hostname matches. Everything the client sends after that point is encrypted, but the client must still trust the application running on the server.

### 4.2 Attack Surface

The architecture exposes several places where things can go wrong. A weak cipher suite can make encryption ineffective. A predictable random number generator can leak keys. A misconfigured certificate can cause the client to accept an impostor. A protocol downgrade can force the use of an old version. Implementation bugs, such as failing to check the certificate chain, break the guarantees entirely.

A classic example is the BEAST attack against TLS 1.0 CBC mode and the POODLE attack against SSL 3.0. Both exploited weaknesses in older record constructions. Another example is the Heartbleed bug, which was an implementation flaw in OpenSSL that allowed reading server memory, not a flaw in the TLS design itself. The lesson is that both the design and the implementation matter.

### 4.3 Detection and Mitigation

 defenders inspect TLS configuration with tools such as `openssl s_client` and SSL Labs. Detection focuses on which versions and cipher suites are enabled and whether certificates are valid. Mitigation follows configuration guidance: enable only TLS 1.2 and 1.3, prefer AEAD suites, disable compression, and keep libraries patched. Configuration pitfalls are covered in `[[TLS-Misconfigurations]]`.

## 5. Practical Implementation

### 5.1 Inspecting the Negotiated Parameters

The following safe command connects to a local or authorized TLS server and prints the negotiated version and cipher suite.

```bash
openssl s_client -connect 127.0.0.1:443 -servername localhost </dev/null 2>/dev/null | grep -E "Protocol|Cipher is"
```

Purpose: reveal which TLS version and cipher suite the server selected. The `-connect` flag supplies the address, and `-servername` supplies the name for certificate selection. The `grep` filter keeps only the protocol line and the cipher line. Dependencies: OpenSSL installed and a TLS server listening on port 443 in a lab. Expected output is two lines, such as `Protocol : TLSv1.3` and `New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384`. This output is illustrative and depends on the server. Common error: an empty result means the connection failed or grep found no match. Verification: compare the result against your intended configuration.

### 5.2 Configuring Modern TLS in Nginx

A server should explicitly select safe versions and suites. The following Nginx snippet does that.

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers off;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
```

Purpose: allow only TLS 1.2 and TLS 1.3 and list approved cipher suites for TLS 1.2. The `ssl_protocols` directive disables older versions. The `ssl_ciphers` directive lists suites in preference order. `ssl_prefer_server_ciphers off` lets TLS 1.3 handle selection itself, which is recommended. Security implication: an outdated list can exclude modern clients or accidentally permit weak suites. Common error: restarting Nginx after changing the file without testing syntax. Verification: run `nginx -t` before reloading.

### 5.3 A Python Client That Enforces TLS 1.2 or Higher

Applications should refuse weak versions. The Python `requests` library uses SSL by default, but the standard library can set a minimum version explicitly.

```python
import ssl
import urllib.request

context = ssl.create_default_context()
context.minimum_version = ssl.TLSVersion.TLSv1_2
response = urllib.request.urlopen("https://127.0.0.1:8443/", context=context)
print(response.status)
```

Purpose: open an HTTPS connection that rejects anything older than TLS 1.2. The `create_default_context` function loads trusted certificates and safe defaults. Setting `minimum_version` refuses older handshakes. The `urlopen` call performs the request, and `print` shows the HTTP status. Dependencies: Python 3.7 or newer and a lab server with a trusted certificate. Expected output is `200` on success. Security implication: using `ssl._create_unverified_context` would disable certificate checking and defeat the protection; never do that outside a controlled test. Common error: an `SSLCertVerificationError` means the certificate is not trusted. Verification: confirm the error is absent with a valid certificate.

## 6. Advanced Topics

### 6.1 TLS 1.3 Simplification

TLS 1.3 redesigned the architecture. It removed static key exchange, compression, renegotiation, and the change-cipher-spec protocol. It encrypted most of the handshake, including certificate messages, which improves privacy. It reduced a full handshake to one round trip and made zero round trip resumption possible. The handshake details are in `[[TLS-1.3-Handshake]]`.

### 6.2 Forward Secrecy in the Architecture

Forward secrecy is the property that a stolen long-term private key does not reveal past sessions. The architecture achieves this when the handshake uses ephemeral Diffie-Hellman, meaning fresh temporary keys for each session. TLS 1.3 requires ephemeral key exchange, so every compliant connection has forward secrecy. TLS 1.2 only has it when an `ECDHE` or `DHE` suite is chosen. The mechanism is explained in `[[Forward-Secrecy]]`.

### 6.3 Alert Protocol and Error Handling

TLS defines alerts such as `bad_certificate`, `unsupported_protocol`, and `handshake_failure`. A fatal alert terminates the connection; a warning alert may not. Applications should log these events for detection but must never expose detailed internal reasons to untrusted clients, because error messages can leak information. This connects to the broader topic of logging in `[[Logging-and-Error-Handling-Web]]`.

## 7. Common Mistakes and Misconceptions

Thinking that TLS authenticates the client by default is a mistake. In the normal web setup only the server presents a certificate. Mutual TLS, where the client also presents one, is used in higher-security systems.

Assuming that a longer key always means a better suite is misleading. The mode of operation and the key exchange method matter as much as key length.

Treating session resumption as free is another error. Zero round trip data can be replayed, so applications must restrict what they allow in it.

Confusing the record protocol with the handshake is common. The handshake sets up keys; the record protocol uses them. They are distinct sub-protocols.

## 8. Worked Example and Record Layout

This section makes the record layer concrete by examining the bytes of a TLS record header and by listing the alerts a client may receive.

### 8.1 Parsing a Record Header

A TLS record begins with a five-byte header. The first byte is the content type, the next two bytes are the protocol version, and the last two bytes are the length of the payload. The following Python example parses those fields from a captured record.

```python
import struct

record = bytes([0x17, 0x03, 0x03, 0x00, 0x20])
ctype, version, length = struct.unpack(">BHH", record[:5])
print("content type:", hex(ctype))
print("version:", hex(version))
print("payload length:", length)
```

Purpose: decode the fixed header of a TLS record. `struct.unpack` with the format `>BHH` reads one byte and two big-endian 16-bit integers. Content type `0x17` means application data. Version `0x0303` means TLS 1.2 or 1.3. The length is the number of bytes that follow. Dependencies: Python 3. Expected output is three lines with the decoded values. This output is illustrative because the bytes are constructed for the example. Common error: using little-endian format produces incorrect lengths. Verification: compare the decoded values with the raw bytes.

### 8.2 Alert Types

Alerts carry protocol errors. The table lists common ones.

| Alert | Meaning | Typical cause |
|---|---|---|
| bad_certificate | A certificate was unacceptable | Chain or signature failure |
| unsupported_protocol | Version not supported | Obsolete or future version |
| handshake_failure | No acceptable parameters | No shared cipher suite |
| bad_record_mac | Integrity check failed | Tampering or key mismatch |
| certificate_expired | Certificate outside validity window | Clock error or missed renewal |

A fatal alert terminates the connection immediately. A warning alert may allow the connection to continue, though clients often treat most alerts as fatal. Applications should log alerts for detection but avoid revealing detailed internal reasons to untrusted parties.

### 8.3 Why the Record Layer Matters for Analysis

When an investigator captures TLS traffic, the record header shows only the content type and an encrypted length. The true message boundaries inside the payload are hidden, which prevents an observer from counting handshake messages reliably. This is one of the privacy benefits of TLS 1.3, where even the certificate is carried as encrypted handshake records. Analysts therefore rely on endpoint logs rather than packet inspection when they need application-level detail.

## 9. Summary

TLS is a stack of four sub-protocols. The handshake negotiates algorithms, authenticates parties, and establishes keys. The record protocol fragments, authenticates, and encrypts data. Alerts report problems, and change-cipher-spec marks a key change in TLS 1.2. Cipher suites bundle the algorithm choices, and a key derivation function produces separate traffic keys. Modern configuration enables only TLS 1.2 and 1.3 with AEAD suites and ephemeral key exchange. These concepts are the foundation for the handshake details, certificate system, and misconfiguration topics that follow.

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF. 2018. Accessed 2026-11-26.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF. July 2026. Obsoletes RFC 8446. Accessed 2026-11-26.
- [RFC 5246: The Transport Layer Security (TLS) Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246) — IETF. 2008. Accessed 2026-11-26.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — IETF. 2010. Accessed 2026-11-26.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF. 2008. Accessed 2026-11-26.
- [TLS 1.3](https://wiki.openssl.org/index.php/TLS1.3) — OpenSSL Project. Accessed 2026-11-26.
- [Transport Layer Security](https://developer.mozilla.org/en-US/docs/Web/Security/Transport_Layer_Security) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [SSL/TLS Deployment Best Practices](https://github.com/ssllabs/research/wiki/SSL-and-TLS-Deployment-Best-Practices) — SSL Labs, Qualys. Accessed 2026-11-26.
