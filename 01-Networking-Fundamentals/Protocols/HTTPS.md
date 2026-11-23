---
title: Hypertext Transfer Protocol Secure
aliases:
  - HTTPS
  - HTTP over TLS
tags:
  - networking
  - application-layer
  - web
  - cryptography
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Hypertext Transfer Protocol Secure

> [!info]+ Key idea
>
> HTTPS is ordinary [[HTTP]] carried inside a [[TLS]] encrypted connection. TLS gives web traffic confidentiality, integrity, and server authentication, so passwords, cookies, and page content cannot be read or changed by an on-path attacker. HTTPS uses TCP port 443 by default.

## Introduction: why HTTP needs a secure wrapper

[[HTTP]] sends messages as plain text. Any device on the path between browser and server can read them, and an attacker can alter them without detection. That is unacceptable for passwords, payment details, session cookies, and even the content of a news page.

HTTPS (HTTP Secure) solves this by running HTTP over Transport Layer Security ([[TLS]]). From the application's point of view, nothing changes: it still sends HTTP requests and receives HTTP responses. The difference is that TLS encrypts and authenticates the bytes before they reach [[TCP]]. HTTPS is not a different application protocol; it is HTTP plus a security layer.

The current definition of the `https` URI scheme is in RFC 9110, which states that the default port is 443. The definition of HTTP over TLS has moved over time: RFC 2818 was the original, and RFC 9110 now covers the scheme while TLS itself is specified in RFC 8446 (TLS 1.3).

> [!note]+ HTTPS and the OSI model
>
> TLS is often described as sitting between the application layer and the transport layer (Layer 4). HTTPS is therefore an application-layer use of HTTP with a security sublayer. The key point for a beginner is that TLS protects the HTTP messages, not the TCP connection itself.

## What TLS provides

TLS gives three security properties, often called the CIA triad:

- Confidentiality: the data is encrypted, so a passive observer cannot read it.
- Integrity: each record includes a message authentication code, so any modification is detected.
- Authentication: the server proves its identity with a digital certificate, so the client knows it is talking to the real site rather than an impostor.

TLS also provides forward secrecy when ephemeral key exchange is used: even if the server's long-term private key is stolen later, past recorded sessions cannot be decrypted.

## Certificates and PKI

A certificate is a digitally signed document that binds a name (such as `www.example.com`) to a public key. It is issued by a Certificate Authority (CA), a trusted organization that verifies the applicant controls the domain before signing. The collection of CAs, certificates, and verification rules is the Public Key Infrastructure (PKI), defined for the web in RFC 5280.

When a browser connects to an HTTPS site, the server sends its certificate chain: its own certificate plus the intermediate CA certificates leading to a root CA. The browser checks:

- Whether the chain leads to a root CA it trusts.
- Whether the certificate is valid for the hostname (the Subject Alternative Name must match).
- Whether the certificate is within its validity dates.
- Whether it has been revoked (via CRL or OCSP, though modern browsers increasingly use other mechanisms).

If any check fails, the browser shows a warning. A valid certificate proves that the server holds the private key corresponding to the certificate's public key, and that a trusted CA endorsed the binding.

## The TLS handshake

Before HTTP data flows, client and server perform the TLS handshake to agree on cryptographic parameters and authenticate the server. The exact message sequence differs between TLS 1.2 and TLS 1.3. The diagram shows a simplified TLS 1.3 handshake, which is the current standard.

```mermaid
sequenceDiagram
    participant C as Client (browser)
    participant S as Server
    C->>S: TCP SYN, SYN-ACK, ACK (port 443)
    C->>S: ClientHello (versions, cipher suites, key share, SNI)
    S->>C: ServerHello (chosen suite, key share)
    S->>C: Certificate + CertificateVerify + Finished (encrypted)
    C->>S: Finished (encrypted)
    Note over C,S: Handshake complete — application keys active
    C->>S: Encrypted HTTP request (GET /)
    S->>C: Encrypted HTTP response (200 OK + content)
```

Key points about the diagram:

- ClientHello lists the TLS versions and cipher suites the client supports, includes a key share for key exchange, and usually carries SNI (Server Name Indication, RFC 6066) so the server knows which certificate to present when several sites share an IP.
- The server chooses parameters, sends its certificate, and proves it holds the private key. In TLS 1.3 almost all handshake messages after ServerHello are already encrypted.
- Finished messages confirm that both sides derived the same keys and that the handshake was not tampered with.
- Only then does HTTP data flow, protected by the negotiated keys.

TLS 1.3 (RFC 8446) completes the handshake in one round-trip time, with an optional 0-RTT mode for resumed connections (which has replay risks). TLS 1.2 typically needs two round trips.

## TLS 1.2 vs TLS 1.3

| Aspect | TLS 1.2 (RFC 5246) | TLS 1.3 (RFC 8446) |
|---|---|---|
| Handshake | Usually 2 round trips | 1 round trip; 0-RTT resumption available |
| Cipher suites | Allows weak/legacy algorithms and key exchange methods | Only modern authenticated encryption (AEAD) suites; removes RSA key transport and static DH |
| Forward secrecy | Optional | Effectively required by the key exchange designs |
| Encryption of handshake | Much of the handshake is in cleartext | Most messages encrypted after ServerHello |
| Legacy features | Supports renegotiation, compression, many extensions | Removes renegotiation, compression, and insecure features |
| Downgrade protection | Weaker | Explicit downgrade signaling in random values |

The practical effect is that TLS 1.3 is both faster and much harder to misconfigure. TLS 1.2 is still widely supported for compatibility but must be configured with strong cipher suites.

## Cipher suites

A cipher suite is a named combination of algorithms: key exchange, authentication, symmetric encryption, and message authentication. An example TLS 1.2 name is `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`: ECDHE for key exchange, RSA for authentication, AES-128 in GCM mode for encryption, and SHA-256 for integrity. TLS 1.3 simplifies this to a small set of suites such as TLS_AES_128_GCM_SHA256, because key exchange and authentication are negotiated separately.

Servers should prefer AEAD ciphers (AES-GCM, ChaCha20-Poly1305), disable old protocols (SSLv2, SSLv3, TLS 1.0, TLS 1.1), and follow current guidance such as RFC 9325 (BCP for TLS). Weak or obsolete configurations are a common finding in security assessments.

## HSTS and downgrade attacks

### Downgrade attacks

An attacker who can modify traffic might try to force a connection to fall back to an older, weaker protocol or cipher. A classic example is SSL stripping: the attacker acts as a man-in-the-middle, presents plain HTTP to the victim, and relays HTTPS to the real server. The victim never sees TLS and their data is exposed.

TLS 1.3 includes downgrade protection (a signal in the random fields that detects tampering with the version negotiation). Certificate validation also stops an attacker without a valid certificate from impersonating the server.

### HSTS

HTTP Strict Transport Security (HSTS, RFC 6797) is a defense against stripping and accidental plain HTTP. A server sends a header such as:

```text
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

The browser then remembers to use only HTTPS for that host for the specified time (one year in this example). Even if the user types `http://`, the browser upgrades to HTTPS before sending anything. The `preload` option lets sites be included in a browser's built-in list, protecting even the first visit. HSTS must be deployed carefully because a wrong setting can make a site unreachable for the duration of max-age.

## Real-world use cases

- Online banking, shopping, email, and any login page.
- Web APIs carrying tokens or personal data.
- Search engines and browsers that mark non-HTTPS sites as "not secure".
- HTTP/2 and HTTP/3: nearly all browsers require TLS for these versions in practice, even though the specifications do not always mandate it.
- VPN-like tunnels and proxies that use the HTTPS port to blend with normal traffic.

## What Wireshark can and cannot see

This is an important practical point for network students.

With HTTPS, a passive capture can still see:

- The TCP and IP headers: source and destination addresses, ports (443), sequence numbers, and packet sizes.
- The TLS handshake: ClientHello, ServerHello, and the certificate (in TLS 1.2 these are largely visible; in TLS 1.3 most handshake messages after ServerHello are encrypted).
- SNI in the ClientHello for TLS 1.2 and usually TLS 1.3, which often reveals the hostname. Encrypted Client Hello (ECH) is designed to hide this.
- Timing and packet lengths, which can leak information about the page or application through traffic analysis.

A passive capture cannot see:

- The HTTP method, URL path, headers, cookies, or body.
- The transmitted content (passwords, messages, page data).

Wireshark can decrypt TLS if you supply the session keys (via the SSLKEYLOGFILE environment variable supported by browsers) or the server's RSA private key for old TLS 1.2 sessions without forward secrecy. In Wireshark, set this under Preferences > Protocols > TLS. TLS 1.3 with forward secrecy cannot be decrypted with just the server key; you need the session secrets.

```text
tls
tls.handshake.type == 1
tls.handshake.type == 2
tls.handshake.extensions_server_name
tcp.port == 443
http
```

The `http` filter will show nothing for an HTTPS stream unless decryption is configured. See [[HTTP]] for the plain HTTP filters and the lab [[Inspecting-HTTP-and-HTTPS]].

## Security implications and defense summary

| Threat | Defense |
|---|---|
| Eavesdropping | TLS encryption with strong AEAD ciphers |
| Tampering | TLS integrity checks |
| Impersonation | Valid certificates and hostname verification |
| SSL stripping / downgrade | HSTS, preloading, TLS 1.3, disabling old versions |
| Stolen session cookies | Secure and HttpOnly cookie flags, HSTS |
| Misissued certificates | Certificate Transparency monitoring, CAA DNS records |

> [!warning]+ Lab boundary
>
> Decrypting TLS with your own browser's key log file is fine on traffic you generate. Do not attempt to intercept or decrypt traffic belonging to other people or systems without explicit authorization.

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [RFC 5246: The Transport Layer Security (TLS) Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246)
- [RFC 6797: HTTP Strict Transport Security (HSTS)](https://www.rfc-editor.org/rfc/rfc6797)
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280)
- [RFC 9325: Recommendations for Secure Use of TLS and DTLS](https://www.rfc-editor.org/rfc/rfc9325)
