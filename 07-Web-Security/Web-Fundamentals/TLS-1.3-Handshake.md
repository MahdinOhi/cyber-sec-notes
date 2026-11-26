---
title: TLS 1.3 Handshake
aliases:
  - TLS v1.3 Handshake
  - TLS 1.3 Full Handshake
tags:
  - web-security
  - web-fundamentals
  - tls
  - handshake
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# TLS 1.3 Handshake

> [!info]+ Key idea
>
> The TLS 1.3 handshake completes in one round trip by letting the client send a key share in its first message. Most handshake messages, including the certificate, are encrypted, and static key exchange, compression, and renegotiation are removed. The current specification is RFC 9846, which obsoletes the earlier RFC 8446.

## 1. Introduction and Fundamentals

TLS 1.3 is the current version of the Transport Layer Security protocol. Its original specification was RFC 8446, published in 2018. As of July 2026, RFC 9846 obsoletes RFC 8446 and is the current specification for version 1.3. Both documents describe the same protocol version; RFC 9846 supersedes the earlier text. This note uses the version 1.3 design that both define.

TLS 1.3 was designed to fix the problems accumulated over two decades of TLS 1.2 experience. The changes fall into two groups. Security changes remove obsolete and dangerous features. Performance changes reduce the number of round trips needed to establish a connection.

A round trip is the time for a message to go from client to server and back. The TLS 1.2 full handshake needs two round trips; TLS 1.3 needs one. On a network with high latency, such as a mobile connection, removing one round trip is a noticeable improvement.

The handshake must still accomplish the same three jobs as any TLS handshake: agree on algorithms, authenticate the server, and create shared keys. TLS 1.3 reorganizes the message flow so these jobs finish sooner and with less exposed information.

Important terms include key share (a client's or server's temporary public value sent early in the handshake), ephemeral key (a key generated fresh for one session), AEAD (Authenticated Encryption with Associated Data, a cipher that encrypts and checks integrity together), and HKDF (HMAC-based Extract-and-Expand Key Derivation Function, the routine that produces traffic keys).

## 2. The Full Handshake Step by Step

The following diagram shows a typical TLS 1.3 handshake. The client sends a key share in its first message, which allows the server to derive keys immediately and begin encrypting its messages.

```mermaid
sequenceDiagram
  participant C as Client
  participant S as Server
  C->>S: ClientHello: version, random, cipher suites, key_share, extensions
  S->>C: ServerHello: chosen version, random, cipher suite, key_share
  Note over C,S: Keys derived here, remaining messages encrypted
  S->>C: EncryptedExtensions
  S->>C: Certificate
  S->>C: CertificateVerify
  S->>C: Finished
  C->>S: Finished
  Note over C,S: Application data can now flow
```

Reading the diagram, the client sends ClientHello with a key share. The server replies with ServerHello and its own key share. At that point both sides can compute shared secrets, so every later message is encrypted. The server sends EncryptedExtensions (extensions that must be protected), its Certificate, a CertificateVerify message that proves possession of the private key, and its Finished message. The client finishes with its own Finished message. Application data can then flow.

### 2.1 ClientHello and Key Share

The client lists supported versions, cipher suites, and extensions. Crucially, it includes a `key_share` extension containing its ephemeral public value for one or more key exchange groups, such as X25519 (an elliptic curve designed for fast key exchange). By sending this value immediately, the client gives the server everything needed to compute the shared secret in one round trip. If the server prefers a different group, it replies with a HelloRetryRequest asking for a new key share, which adds a round trip.

### 2.2 ServerHello and Key Derivation

The server selects a cipher suite and sends its own key share. Both sides now compute the same shared secret using ephemeral Diffie-Hellman. TLS 1.3 uses HKDF to derive several keys from that secret, including a handshake traffic secret for protecting handshake messages and an application traffic secret for protecting data.

### 2.3 Encrypted Server Messages

The server sends EncryptedExtensions, then its Certificate chain, then CertificateVerify. CertificateVerify is a digital signature over the handshake transcript, which is the running hash of all messages exchanged so far. This signature proves the server owns the private key matching the certificate and that the handshake was not altered. The server's Finished message is a keyed hash of the transcript; it confirms that the server derived the same keys.

### 2.4 Client Finished

The client sends its own Finished message, also a keyed hash of the transcript. Once the server verifies it, the handshake is complete. Because every message after ServerHello is encrypted, an observer cannot read the certificate or the extensions, which improves privacy compared with TLS 1.2.

## 3. Security Analysis

### 3.1 Removed Features

TLS 1.3 removes several features that caused past problems. Static RSA key exchange is gone, so every handshake uses ephemeral key exchange and therefore has forward secrecy. Compression is removed, which eliminates CRIME-style attacks. Renegotiation is removed, which eliminates the renegotiation prefix flaw. Obsolete cipher modes such as CBC are removed in favor of AEAD only.

### 3.2 Downgrade Protection

TLS 1.3 includes an explicit downgrade defense. If a client offered TLS 1.3 but the connection ends up at TLS 1.2, the server places a special eight-byte sentinel at the end of its random field. The value `44 4F 57 4E 47 52 44 01`, which spells "DOWNGRD" with a final byte of 01, indicates a fallback to TLS 1.2. The value ending in 00 indicates a fallback to TLS 1.1 or earlier. A TLS 1.3-capable client that sees these values aborts the connection. This prevents an attacker from silently forcing an older version. The broader topic is covered in `[[TLS-Downgrade-Protection]]`.

### 3.3 Zero Round Trip Resumption

TLS 1.3 supports a 0-RTT mode. A client that previously connected can send early application data in its first flight, using a pre-shared key from the earlier session. This removes handshake latency entirely for that data. The trade-off is that early data is not replay-protected by default. An attacker who captures the early data can resend it, and a server might process it twice. Applications should therefore limit 0-RTT to idempotent requests, such as a read-only GET, and never use it for state-changing operations such as a payment.

### 3.4 Privacy Improvement

Because the certificate is encrypted, a passive observer can no longer easily determine which site a user is visiting from the handshake alone. Server Name Indication, however, is still sent in cleartext in the standard handshake, though the TLS 1.3 encrypted client hello extension can protect it. This is an area of ongoing development.

## 4. Practical Implementation

### 4.1 Confirming a TLS 1.3 Connection

The following safe command verifies that a server negotiates TLS 1.3 and reports the cipher suite.

```bash
openssl s_client -connect 127.0.0.1:443 -servername localhost -tls1_3 </dev/null 2>/dev/null | grep -E "Protocol|Cipher is"
```

Purpose: force TLS 1.3 and read the negotiated parameters. The `-tls1_3` flag restricts the client to version 1.3. The `grep` filter selects the relevant lines. Dependencies: OpenSSL 1.1.1 or newer and a lab server with TLS 1.3 enabled. Expected output shows `Protocol : TLSv1.3` and a suite such as `TLS_AES_256_GCM_SHA384`. This output is illustrative. Common error: an older OpenSSL build does not recognize `-tls1_3`. Verification: confirm the suite name begins with `TLS_` and contains `GCM` or `CHACHA`.

### 4.2 Enabling Only TLS 1.2 and 1.3 in Nginx

The following configuration enables the two safe versions. TLS 1.3 is negotiated automatically when both sides support it.

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
```

Purpose: allow TLS 1.3 and a safe TLS 1.2 fallback. The `ssl_protocols` directive excludes SSL and TLS 1.0 and 1.1. The `ssl_ciphers` list applies to TLS 1.2; TLS 1.3 suites are controlled by the TLS library. Security implication: disabling TLS 1.2 entirely is possible but may break older clients. Common error: assuming the `ssl_ciphers` list controls TLS 1.3 suites; it does not. Verification: run `nginx -t` and re-run the `s_client` check.

### 4.3 A Node.js Server Restricting TLS Versions

The Express.js framework runs on Node.js, a JavaScript runtime. The underlying HTTPS module can set a minimum and maximum version.

```javascript
const https = require('https');
const fs = require('fs');

const options = {
  key: fs.readFileSync('/lab/key.pem'),
  cert: fs.readFileSync('/lab/cert.pem'),
  minVersion: 'TLSv1.2',
  maxVersion: 'TLSv1.3'
};

https.createServer(options, (req, res) => {
  res.end('secure local response');
}).listen(8443, '127.0.0.1');
```

Purpose: run a local HTTPS server that accepts only TLS 1.2 and 1.3. The `key` and `cert` options load a lab certificate. `minVersion` and `maxVersion` bound the accepted versions. The handler returns a short response. Dependencies: Node.js 12 or newer and a self-signed certificate created in the lab. Expected behavior: clients using older versions are rejected. Security implication: a self-signed certificate will not be trusted by browsers; this is acceptable only inside the lab. Common error: file paths that do not exist cause a startup failure. Verification: connect with `openssl s_client -connect 127.0.0.1:8443`.

### 4.4 A Vulnerable and Secure 0-RTT Setting in Nginx

Early data must be limited carefully. The vulnerable configuration accepts 0-RTT without restriction.

```nginx
ssl_early_data on;
```

The secure alternative keeps 0-RTT available but documents that the application must reject replayable operations.

```nginx
ssl_early_data on;
proxy_set_header Early-Data $ssl_early_data;
```

Purpose: pass an `Early-Data` header to the application so it can refuse state-changing requests that arrived as early data. The variable `$ssl_early_data` is set when the request used 0-RTT. Dependencies: Nginx built with TLS 1.3 support. Security implication: without this header, the application cannot tell whether a request replayed. Common error: enabling early data on endpoints that perform purchases. Verification: use browser developer tools to inspect whether requests carry the header.

## 5. Advanced Topics

### 5.1 helloRetryRequest

If the client's initial key share uses a group the server does not support, the server sends HelloRetryRequest naming an acceptable group. The client generates a new key share and repeats ClientHello. This adds one round trip but preserves security. Well-configured clients guess the most common group, X25519, to avoid the extra trip.

### 5.2 Post-Quantum Hybrid Key Exchange

As quantum computers threaten classical public-key algorithms, deployments are adopting hybrid key exchange that combines a classical algorithm such as X25519 with a post-quantum algorithm. TLS 1.3 extensions allow multiple key shares, so a client can offer both and the result remains secure if either algorithm holds. This is an active area of standardization and deployment.

### 5.3 Encrypted Client Hello

Encrypted Client Hello, abbreviated ECH, hides the Server Name Indication by encrypting the ClientHello extensions with a key obtained from DNS. It addresses the remaining privacy leak in TLS 1.3. Deployment depends on DNS-over-HTTPS or DNS-over-TLS for the key distribution. Students should treat ECH as a developing feature rather than a universal default.

## 6. Common Mistakes and Misconceptions

Assuming TLS 1.3 is simply TLS 1.2 with a smaller number is wrong. The message flow, key derivation, and cipher suite structure all changed.

Believing that 0-RTT is always safe is a serious error. Early data can be replayed, so only idempotent operations belong there.

Thinking that the certificate is still visible in the handshake is incorrect for TLS 1.3. It is encrypted after ServerHello. Server Name Indication remains visible unless ECH is used.

Confusing RFC 8446 and RFC 9846 is easy. Both describe TLS 1.3; RFC 9846 is the newer document that obsoletes RFC 8446 as of July 2026. State the current status explicitly when referencing the specification.

## 7. Worked Transcript and Cipher Considerations

A transcript of a TLS 1.3 handshake shows how much earlier encryption begins compared with TLS 1.2.

### 7.1 Annotated Message Order

| Order | Message | Encrypted? | Purpose |
|---|---|---|---|
| 1 | ClientHello | Partly | Offer versions, suites, key share, extensions |
| 2 | ServerHello | Partly | Select version, suite, key share |
| 3 | EncryptedExtensions | Yes | Protected extensions |
| 4 | Certificate | Yes | Server identity and chain |
| 5 | CertificateVerify | Yes | Signature over the transcript |
| 6 | Finished | Yes | Keyed hash of the transcript |
| 7 | Finished from client | Yes | Client confirms keys |

Only the first two messages are visible to an observer, and the key share values in them are public by design. Everything after ServerHello is encrypted. This is a major privacy improvement over TLS 1.2, where the certificate was sent in cleartext.

### 7.2 Why One Round Trip Is Enough

In TLS 1.2 the client had to wait for the server's key exchange before it could compute the shared secret. In TLS 1.3 the client sends its key share in the first message. The server sends its own share in the reply, so both sides can derive keys immediately after ServerHello. The server can then encrypt all remaining messages in the same flight, removing a full round trip.

### 7.3 Named Groups and Key Shares

A key share names an elliptic curve group. X25519 is widely preferred because it is fast and carefully designed. A client that guesses the wrong group receives a HelloRetryRequest, which adds a round trip. Well-tested libraries send X25519 by default to avoid this.

### 7.4 Observing the Negotiated Group

The following safe command reports the group used in a local TLS 1.3 handshake.

```bash
openssl s_client -connect 127.0.0.1:443 -servername localhost -tls1_3 </dev/null 2>/dev/null | grep -i "negotiated group"
```

Purpose: confirm which elliptic curve group the client and server selected. Dependencies: OpenSSL 1.1.1 or newer and a lab server. Expected output is a line naming a group such as `X25519`. This output is illustrative. Common error: an older OpenSSL build does not print the group. Verification: compare the result with the server configuration.

> [!important]+ Specification status
>
> RFC 8446 was the original TLS 1.3 specification. As of July 2026, RFC 9846 obsoletes RFC 8446 and is the current specification. Both describe version 1.3, so the protocol behavior in this note is unchanged; only the authoritative document changed.

## 8. Summary

The TLS 1.3 handshake completes in one round trip by including a key share in ClientHello. After ServerHello, all messages are encrypted, including the certificate. Static key exchange, compression, renegotiation, and CBC suites are removed. Forward secrecy is mandatory, and downgrade protection uses a sentinel in the server random. Zero round trip resumption improves latency but requires replay care. The current specification is RFC 9846, which obsoletes RFC 8446. These facts underpin the certificate and configuration topics that follow.

## References

- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF. July 2026. Obsoletes RFC 8446. Accessed 2026-11-26.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF. 2018. Obsoleted by RFC 9846. Accessed 2026-11-26.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — IETF. 2010. Accessed 2026-11-26.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF. 2016. Accessed 2026-11-26.
- [TLS Encrypted Client Hello Internet-Draft](https://datatracker.ietf.org/doc/draft-ietf-tls-esni/) — IETF TLS Working Group. Accessed 2026-11-26.
- [An Overview of TLS 1.3 and QVARY](https://www.openssl.org/blog/blog/2016/05/04/tlsv1.3/) — OpenSSL Project. Accessed 2026-11-26.
- [TLS 1.3](https://wiki.openssl.org/index.php/TLS1.3) — OpenSSL Project. Accessed 2026-11-26.
- [SSL and TLS Deployment Best Practices](https://github.com/ssllabs/research/wiki/SSL-and-TLS-Deployment-Best-Practices) — SSL Labs, Qualys. Accessed 2026-11-26.
