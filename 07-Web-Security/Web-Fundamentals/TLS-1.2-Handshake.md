---
title: TLS 1.2 Handshake
aliases:
  - TLS v1.2 Handshake
  - TLS 1.2 Full Handshake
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

# TLS 1.2 Handshake

> [!info]+ Key idea
>
> The TLS 1.2 handshake is a multi-message negotiation that agrees on algorithms, proves the server's identity with a certificate, and builds shared secret keys before any application data is sent. It normally takes two round trips and includes a change-cipher-spec signal before each side's Finished message.

## 1. Introduction and Fundamentals

The TLS 1.2 handshake is defined in RFC 5246. It is the older of the two versions still considered safe, the newer being TLS 1.3. Many systems still support TLS 1.2 for compatibility, so a security student must understand it.

A handshake is the opening exchange of messages in which the client and server prepare a secure connection. The word handshake is used because the two parties go back and forth, each step depending on the previous one. At the end of a successful handshake, both sides hold identical session keys and have confirmed that no attacker altered the messages.

The handshake must solve three problems. First, the two sides must agree on which cryptographic algorithms to use; they may support different sets. Second, the client must verify that the server is who it claims to be. Third, they must create shared secret keys without sending those keys directly over the network, because the network is assumed to be observed by attackers.

A round trip is the time for a message to travel from client to server and a reply to travel back. The TLS 1.2 full handshake needs two round trips before application data can flow. TLS 1.3 reduces this to one. Understanding where the round trips occur helps explain the performance difference between the versions.

Key terms used here include client (the party that initiates the connection, usually a browser), server (the party that responds, usually a website), cipher suite (a named set of algorithms), random (a freshly generated value used in key calculation), and pre-master secret (a temporary shared value from which keys are derived).

## 2. The Full Handshake Step by Step

The following diagram shows a typical TLS 1.2 handshake that uses an ephemeral Diffie-Hellman key exchange and a single certificate for the server. The labels are brief; each is explained after the diagram.

```mermaid
sequenceDiagram
  participant C as Client
  participant S as Server
  C->>S: ClientHello: version, random, cipher suites, extensions
  S->>C: ServerHello: chosen version, random, cipher suite
  S->>C: Certificate: server identity and public key
  S->>C: ServerKeyExchange: ephemeral DH parameters and signature
  S->>C: ServerHelloDone
  C->>S: ClientKeyExchange: client ephemeral DH value
  C->>S: ChangeCipherSpec
  C->>S: Finished: encrypted verify data
  S->>C: ChangeCipherSpec
  S->>C: Finished: encrypted verify data
```

Reading the diagram from top to bottom, the client begins with ClientHello. The server answers with ServerHello, then sends its Certificate, its key exchange message, and finally ServerHelloDone to mark the end of its first flight of messages. The client then sends its key exchange message, switches to encryption with ChangeCipherSpec, and sends its Finished message. The server mirrors that with its own ChangeCipherSpec and Finished. After the last Finished message, application data such as an HTTP request can be sent.

### 2.1 ClientHello

The client sends the highest TLS version it supports, a random value, a list of cipher suites in preference order, and extensions. Extensions are optional blocks that carry additional information, such as Server Name Indication, abbreviated SNI, which tells the server which hostname the client wants when one server hosts many sites. The extension `signature_algorithms` lists which signature methods the client accepts.

### 2.2 ServerHello

The server picks one cipher suite from the client's list and returns its own random value. The two random values will later feed into key derivation. If the server picks a weak suite or an old version, the client can reject the connection, but many clients accept whatever the server chooses within their supported range.

### 2.3 Certificate and ServerKeyExchange

The server sends its X.509 certificate, a digital document that binds a public key to a hostname. The client will validate this certificate chain. For an ephemeral Diffie-Hellman exchange, the server also sends ServerKeyExchange, which contains its temporary public parameters and a digital signature over them. A digital signature is a value created with a private key that anyone with the public key can verify, proving the parameters came from the certificate owner and were not changed.

### 2.4 ServerHelloDone and ClientKeyExchange

ServerHelloDone simply signals that the server has finished its initial messages. The client then sends ClientKeyExchange, containing its own temporary public value. At this point both sides can compute the pre-master secret independently by combining their private value with the other side's public value. An eavesdropper who sees only the public values cannot compute the secret; this is the core property of Diffie-Hellman.

### 2.5 ChangeCipherSpec and Finished

ChangeCipherSpec is a one-byte message announcing that subsequent records will use the newly derived keys. The Finished message is the first protected message. It contains a hash of all previous handshake messages, encrypted with the new keys. Because an attacker cannot produce a valid encrypted hash without the keys, the Finished message proves that the handshake was not tampered with. The server repeats the same two messages. Only after both Finished messages are verified is the connection considered secure.

## 3. Security Analysis

### 3.1 Authentication and Its Limits

In the standard handshake the server authenticates; the client does not. Mutual TLS, where the client also sends a Certificate and CertificateVerify message, is possible but rare on the public web. A student should remember that a valid server certificate does not prove the client is legitimate.

### 3.2 Downgrade Risk

TLS 1.2 supports old cipher suites and older protocol versions. An attacker who can interfere with the handshake may strip strong suites from the ClientHello or announce an old version, hoping the server and client settle on a weak configuration. TLS 1.3 introduced a specific defense using a sentinel value in the server random; that mechanism is described in `[[TLS-Downgrade-Protection]]`. For TLS 1.2, the safest defense is to disable old versions and weak suites entirely.

### 3.3 Weak Suites and Static RSA

A TLS 1.2 suite such as `TLS_RSA_WITH_AES_128_CBC_SHA` uses static RSA key exchange. In that mode the client encrypts the pre-master secret with the server's public key, and the server decrypts it with its private key. This design lacks forward secrecy: if an attacker later steals the server's private key, they can decrypt every recorded session that used that key. Ephemeral suites such as `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` avoid this. Forward secrecy is covered in `[[Forward-Secrecy]]`.

### 3.4 Implementation Pitfalls

Historical attacks exploited implementation details rather than the specification. The BEAST attack targeted predictions in CBC initialization vectors in TLS 1.0. The POODLE attack exploited SSL 3.0 padding. The CRIME and BREACH attacks exploited TLS and HTTP compression. These incidents show why modern guidance disables compression and obsolete versions.

## 4. Practical Implementation

### 4.1 Observing a TLS 1.2 Handshake with OpenSSL

The following command forces a TLS 1.2 connection to a server you control and reports the handshake details. It is a passive inspection command that sends no application data.

```bash
openssl s_client -connect 127.0.0.1:443 -servername localhost -tls1_2 -msg </dev/null 2>/dev/null | grep -E "Protocol|Cipher is|ClientHello|ServerHello|Certificate|Finished"
```

Purpose: confirm the server negotiates TLS 1.2 and observe the handshake message flow. The `-tls1_2` flag restricts the client to TLS 1.2. The `-msg` flag prints handshake messages. The `grep` filter keeps selected lines. Dependencies: OpenSSL and a lab server that still enables TLS 1.2. Expected output includes a protocol line showing `TLSv1.2`, a cipher line, and handshake message names. This output is illustrative; exact values depend on the server. Common error: the command may fail if the server only accepts TLS 1.3. Verification: check the cipher name against your intended suite list.

### 4.2 Disabling Weak TLS 1.2 Suites in Nginx

The following server configuration removes static RSA and CBC suites, leaving only ephemeral AEAD suites.

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
```

Purpose: require ephemeral key exchange and authenticated encryption for TLS 1.2. Every listed suite begins with `ECDHE`, so forward secrecy is guaranteed. The `GCM` mode is an AEAD mode, so integrity is strong. Dependencies: Nginx with a modern OpenSSL build. Security implication: clients that only support old suites will be refused, which is the intended behavior. Common error: including a suite name not recognized by the installed OpenSSL version. Verification: run `nginx -t` and then re-run the `s_client` command above.

### 4.3 A Vulnerable and a Secure Python Setting

A developer can accidentally request old versions. The first example is insecure because it allows TLS 1.0.

```python
import ssl
import socket

context = ssl.SSLContext(ssl.PROTOCOL_TLS_CLIENT)
context.minimum_version = ssl.TLSVersion.TLSv1  # Vulnerable: allows obsolete TLS 1.0
```

The secure alternative sets a modern minimum and uses default certificate verification.

```python
import ssl

context = ssl.create_default_context()
context.minimum_version = ssl.TLSVersion.TLSv1_2
```

Purpose: show the difference between a permissive and a strict client context. `PROTOCOL_TLS_CLIENT` enables certificate checking but the explicit `TLSv1` minimum defeats safety by allowing an obsolete version. `create_default_context` loads trusted roots and `minimum_version` enforces TLS 1.2 or newer. Dependencies: Python 3.7 or newer. Expected behavior: the secure context rejects an old server during the handshake. Common error: catching the resulting `SSLError` and silently continuing, which reopens the weakness. Verification: connect to a lab server and inspect the negotiated version.

## 5. Advanced Topics

### 5.1 Session Resumption in TLS 1.2

A resumed handshake skips most messages by reusing a session identifier or a session ticket. A session ticket is an encrypted blob stored by the client and presented later. The server decrypts it to recover the previous session state. Resumption lowers latency but requires careful ticket key rotation; a stolen ticket key can decrypt recorded resumed sessions.

### 5.2 Renegotiation

TLS 1.2 allowed renegotiation, a second handshake inside an existing connection. Renegotiation was the source of a serious flaw where an attacker could prefix data before a client renegotiated, causing the server to treat attacker data as the client's. RFC 5746 added a secure renegotiation indication extension. TLS 1.3 removed renegotiation entirely.

### 5.3 Certificate Request and Mutual TLS

When a server sends a CertificateRequest message, the client must also present a certificate and prove possession of the private key with a CertificateVerify message. This is mutual TLS, used in service-to-service communication and some enterprise portals. It adds a third round trip element and requires client certificate management.

## 6. Common Mistakes and Misconceptions

Believing that TLS 1.2 always provides forward secrecy is wrong. Only ephemeral suites do; static RSA suites do not. Checking the cipher name is essential.

Assuming the handshake encrypts everything from the first message is incorrect. ClientHello and ServerHello are sent in cleartext in TLS 1.2. Sensitive extensions in those messages can leak information.

Thinking that the ChangeCipherSpec message is optional is a mistake. It is required in TLS 1.2 and marks the precise point where encryption begins. TLS 1.3 removed it because encryption starts earlier.

Confusing the pre-master secret with the master secret is common. The pre-master secret is the raw shared value; the master secret is derived from it together with both random values.

## 7. Worked Transcript and Message Timing

A transcript is the ordered list of handshake messages. Reading one helps students see why the TLS 1.2 handshake needs two round trips and where each key becomes usable.

### 7.1 Annotated Message Order

| Order | Message | Encrypted? | Purpose |
|---|---|---|---|
| 1 | ClientHello | No | Offer versions, suites, extensions, random |
| 2 | ServerHello | No | Select version and suite, send random |
| 3 | Certificate | No | Present server identity |
| 4 | ServerKeyExchange | No | Send ephemeral parameters and signature |
| 5 | ServerHelloDone | No | End the server flight |
| 6 | ClientKeyExchange | No | Send client ephemeral value |
| 7 | ChangeCipherSpec | No | Announce switch to new keys |
| 8 | Finished | Yes | Prove transcript integrity |
| 9 | ChangeCipherSpec | No | Server announces switch |
| 10 | Finished | Yes | Server proves transcript integrity |

The first six messages are visible to an observer in TLS 1.2. This is why the certificate and extensions leak information in this version. The two Finished messages are the first protected messages.

### 7.2 Counting the Round Trips

The client sends messages 1 and waits. The server replies with messages 2 through 5, which completes the first round trip. The client sends messages 6 through 8, and the server replies with messages 9 and 10, completing the second round trip. Only then can the HTTP request be sent. On a link with 100 milliseconds of latency, the handshake adds roughly 200 milliseconds before the first byte of application data.

### 7.3 Observing Message Flow Safely

The following command prints handshake messages from a lab server. It reads public protocol information only.

```bash
openssl s_client -connect 127.0.0.1:443 -servername localhost -tls1_2 -msg </dev/null 2>/dev/null | grep -E "ClientHello|ServerHello|Certificate|ServerKeyExchange|Finished"
```

Purpose: display the handshake message names in order. The `-msg` flag prints parsed handshake messages. The `grep` filter keeps the relevant lines. Dependencies: OpenSSL and a lab server that still supports TLS 1.2. Expected output lists the message names in the order shown in the table. This output is illustrative. Common error: the command produces no output if the server only accepts TLS 1.3. Verification: compare the observed order with the table.

### 7.4 A Configuration Mistake to Avoid

Some administrators set a cipher list that includes both ephemeral and static suites, believing the client will choose the strongest. In TLS 1.2 the server chooses from the client list according to its own preference setting. If `ssl_prefer_server_ciphers` is enabled and the list is long, a weak suite may be selected for a client that offered both. The secure practice is a short list containing only approved suites. This connects to the broader configuration guidance in `[[TLS-Misconfigurations]]`.

> [!note]+ ClientHello is visible
>
> In TLS 1.2 the client's extensions, including Server Name Indication, are sent in cleartext. An observer can see which hostname the client requested. TLS 1.3 encrypts more of the handshake and offers an encrypted client hello extension for the remaining leak.

## 8. Summary

The TLS 1.2 handshake proceeds through ClientHello, ServerHello, Certificate, ServerKeyExchange, ServerHelloDone, ClientKeyExchange, ChangeCipherSpec, and Finished messages. It negotiates algorithms, authenticates the server, and derives keys in two round trips. Security depends on choosing ephemeral AEAD suites, validating certificates, and disabling obsolete versions. Old features such as static RSA, compression, and renegotiation carry known risks. TLS 1.3 was designed to remove these weaknesses, and it is the subject of the next note.

## References

- [RFC 5246: The Transport Layer Security (TLS) Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246) — IETF. 2008. Accessed 2026-11-26.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF. 2018. Accessed 2026-11-26.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF. July 2026. Obsoletes RFC 8446. Accessed 2026-11-26.
- [RFC 5746: Transport Layer Security (TLS) Renegotiation Indication Extension](https://www.rfc-editor.org/rfc/rfc5746) — IETF. 2010. Accessed 2026-11-26.
- [RFC 7525: Recommendations for Secure Use of TLS and DTLS](https://www.rfc-editor.org/rfc/rfc7525) — IETF. 2015. Accessed 2026-11-26.
- [SSL and TLS Deployment Best Practices](https://github.com/ssllabs/research/wiki/SSL-and-TLS-Deployment-Best-Practices) — SSL Labs, Qualys. Accessed 2026-11-26.
- [OpenSSL s_client documentation](https://docs.openssl.org/master/man1/openssl-s_client/) — OpenSSL Project. Accessed 2026-11-26.
