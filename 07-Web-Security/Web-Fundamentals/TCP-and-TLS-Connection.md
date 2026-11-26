---
title: TCP and TLS Connection
aliases:
  - TCP TLS Connection Setup
  - Connection Establishment for HTTPS
tags:
  - web-security
  - web-fundamentals
  - networking
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# TCP and TLS Connection

> [!info]+ Key idea
>
> Before an HTTP message can be sent over HTTPS, the client resolves a name, opens a reliable TCP connection, and negotiates a TLS session that authenticates the server and creates encryption keys. The three-way TCP handshake establishes delivery, and the TLS handshake establishes trust and secrecy. Mistakes in either handshake expose traffic to interception.

## What This Connection Does

A browser cannot send an HTTP request until it has a working path to the server. That path is built in stages. First, DNS resolution turns a hostname into an IP address. Second, the Transmission Control Protocol (TCP) creates a reliable byte stream between the two machines. Third, Transport Layer Security (TLS) authenticates the server and derives keys that encrypt and verify messages. Only then does HTTP run on top.

Each stage solves a different problem. DNS solves naming. TCP solves reliable delivery over an unreliable network. TLS solves confidentiality, integrity, and authentication. Understanding the split helps you place controls correctly: a firewall works at the network level, a TCP guard at the transport level, and certificate validation at the TLS level.

> [!note]+
> The transport and the security layer are independent. TCP can carry plain HTTP or TLS. TLS can in principle run over other transports, but on the Web it almost always runs over TCP for HTTP/1.1 and HTTP/2, and over QUIC for HTTP/3. See [[HTTP-3]].

## TCP Fundamentals

TCP is a connection-oriented transport protocol defined in RFC 9293. Connection-oriented means the two endpoints establish state before exchanging data. TCP provides several guarantees:

- Reliable delivery: data that is lost is retransmitted.
- Ordered delivery: bytes arrive in the order they were sent.
- Error detection: a checksum detects corrupted segments.
- Flow control: the receiver advertises how much data it can accept.
- Congestion control: the sender slows down when the network is busy.

A TCP segment has a header with source and destination ports, sequence and acknowledgment numbers, flags, a window size, and a checksum. Ports identify applications on each host. Port 80 is the default for HTTP and port 443 for HTTPS. The sequence number identifies the position of a byte in the stream. The acknowledgment number tells the sender which bytes arrived.

### The Three-Way Handshake

The handshake establishes initial sequence numbers on both sides.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN with client sequence number
    S->>C: SYN-ACK with server sequence number and acknowledgment
    C->>S: ACK acknowledging server sequence number
    C->>S: HTTP or TLS data begins
```

The client sends a synchronize (SYN) segment. The server replies with synchronize-acknowledge (SYN-ACK). The client sends an acknowledgment (ACK). After this exchange, both sides consider the connection established. This three-step exchange prevents old, delayed packets from being mistaken for a new connection.

Connection teardown normally uses four segments because each side closes independently. A FIN segment signals that a side has no more data. Half-open connections occur when one side closes and the other does not, which attackers can exploit to exhaust resources.

### Flow Control and Congestion Control

Flow control protects the receiver. The receiver advertises a receive window, which is the amount of buffered data it can accept. The sender must not send more than that window allows. Congestion control protects the network. Algorithms such as slow start, congestion avoidance, fast retransmit, and fast recovery probe available capacity and back off when loss occurs. These mechanisms matter for security because denial-of-service attacks can target them, for example by keeping many connections half-open.

## TLS Fundamentals

TLS is a cryptographic protocol that provides three properties. Confidentiality means a party on the network cannot read the messages. Integrity means a party on the network cannot change messages without detection. Authentication means the client can verify that it is talking to the right server. TLS also supports optional client authentication with certificates.

TLS sits between the transport and application layers. It records HTTP messages, encrypts them, and adds a integrity check. The set of algorithms used for a session is called a cipher suite. A modern cipher suite names an authenticated encryption algorithm and a key exchange method.

### Protocol Versions

TLS evolved from the Secure Sockets Layer (SSL) protocol, which is now deprecated. TLS 1.0 and TLS 1.1 were deprecated by RFC 8996. TLS 1.2, defined in RFC 5246, remained widely used for years. TLS 1.3 was first defined in RFC 8446 in 2018. In July 2026, RFC 9846 obsoleted RFC 8446 as the current specification for TLS 1.3. When you read older articles that cite RFC 8446, treat them as describing the same protocol version but not the current normative text. See the References for both documents.

> [!important]+ Version facts checked
>
> RFC 8446 defined TLS 1.3 in 2018. RFC 9846, published in July 2026, obsoletes RFC 8446. Both are listed in References. TLS 1.0 and 1.1 are deprecated by RFC 8996. These statuses were checked against the style guide on 2026-11-26.

## The TLS 1.3 Handshake

TLS 1.3 reduced handshake latency and removed obsolete algorithms. The typical flow is one round trip.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello with key share and supported versions
    S->>C: ServerHello with key share
    S->>C: Certificate and CertificateVerify
    S->>C: Finished
    C->>S: Finished
    C->>S: Encrypted HTTP request
    S->>C: Encrypted HTTP response
```

The client sends a ClientHello that lists supported versions, cipher suites, and a key share for key agreement. The server replies with a ServerHello containing its key share. The two sides combine their contributions to produce a shared secret using a key agreement algorithm such as Elliptic Curve Diffie-Hellman Ephemeral (ECDHE). The word ephemeral means the keys are generated for this session and discarded afterward, which provides forward secrecy. See [[Forward-Secrecy]].

The server then sends its certificate chain so the client can authenticate it. The CertificateVerify message proves that the server holds the private key matching the certificate. The Finished messages confirm that both sides derived the same keys and that the handshake was not altered. After that, application data is encrypted.

TLS 1.3 supports early data, often called 0-RTT, where the client sends application data in the first flight using a key from a previous session. This reduces latency but weakens replay protection. Servers must limit which requests accept early data, typically allowing only safe methods such as GET. See [[TLS-1.3-Handshake]] for full detail.

## Security Analysis

Attacks against this stage target the handshake, the keys, or the identity checks.

Threats and root causes:

- Man-in-the-middle attack. An attacker relays and modifies traffic. TLS prevents this only if the client validates the certificate chain and hostname correctly.
- Downgrade attack. An attacker forces an older protocol version with weaker properties. TLS 1.3 includes downgrade protection markers in the random values. See [[TLS-Downgrade-Protection]].
- Weak cipher suites and obsolete versions. Old algorithms such as RC4 and static RSA key exchange lack modern properties.
- Certificate validation failures. Accepting self-signed certificates or ignoring hostname mismatches defeats authentication. See [[Certificate-Validation]].
- SYN flood denial of service. An attacker sends many SYN segments and never completes the handshake, filling the server's connection table. SYN cookies and rate limits help.
- TCP reset injection. An attacker who guesses sequence numbers can inject a reset and break a connection. Encryption does not stop resets, but sequence numbers are harder to guess on modern systems.
- Replay of 0-RTT data. Early data can be captured and resent, so non-idempotent actions must not use it.
- Traffic analysis. Encryption hides content but not timing, packet sizes, or destination addresses.

Prerequisites for interception include a network position and, for TLS, a way to make the client accept a false certificate. Downgrade attacks need the client and server to support weak versions. SYN floods need raw packet sending capability.

Impact includes credential theft, session hijacking, data modification, and outages.

Detection includes monitoring TLS versions and cipher suites in use, alerting on certificate validation errors, watching for unusual connection rates, and reviewing logs for handshake failures.

Prevention and mitigation:

- Use TLS 1.3 where possible and TLS 1.2 as an accepted fallback. Disable TLS 1.0 and 1.1.
- Prefer AEAD cipher suites such as AES-GCM or ChaCha20-Poly1305.
- Validate certificate chains, expiry, purpose, and hostname. Never disable validation in production.
- Enable HSTS so browsers refuse plain HTTP. See [[HSTS]].
- Use SYN cookies, connection timeouts, and rate limits on servers.
- Allow 0-RTT only for safe requests, or disable it.
- Keep libraries patched, because implementations often contain bugs.

> [!warning]+ TLS protects the hop, not the endpoint
>
> If the client machine has malware or the server application has a flaw, TLS does not help. Encryption protects data in transit only. See [[HTTP-versus-HTTPS]].

Limitations include the plaintext destination address and the trust placed in certificate authorities. A compromised certificate authority can issue a certificate for a site it does not control. Certificate transparency logs help detect this; see [[Certificate-Authorities-and-Chains]].

## Practical Examples

The examples inspect a local or public TLS endpoint without attacking it.

### Example 1: Inspecting a TLS handshake with openssl

```bash
openssl s_client -connect www.example.com:443 -tls1_3 -servername www.example.com
```

Purpose: `s_client` opens a TLS connection and prints details about the negotiated version, cipher suite, and certificate chain. `-tls1_3` requests TLS 1.3. `-servername` sets the Server Name Indication (SNI), which tells the server which virtual host is wanted.

Prerequisites: OpenSSL 3.x installed in a lab.

Expected output is illustrative: a line such as `Protocol: TLSv1.3` and `Cipher is TLS_AES_256_GCM_SHA384`, followed by a certificate chain.

Security implications: this tool verifies the protocol but by default may still return a verification error if the hostname does not match. Always check the verification line. Do not add `-verify 0` in production checks.

Common errors: a handshake failure means the server does not support the requested version or the network blocks the connection.

Verification: repeat without `-tls1_3` and compare the negotiated version, then check the certificate subject against the hostname.

### Example 2: Forcing a modern TLS version with curl

```bash
curl -I --tlsv1.2 --tls-max 1.3 https://www.example.com/
```

Purpose: `--tlsv1.2` sets the minimum version and `--tls-max 1.3` sets the maximum. This confirms that a server supports modern versions and refuses older ones.

Prerequisites: curl built with TLS support.

Expected output is illustrative: response headers from the site. A version error means the negotiated version was outside the range.

Security implications: allowing old versions weakens all users. Test your own services with a range of versions and disable deprecated ones.

Verification: try `--tls-max 1.1` against a hardened service and confirm the connection is refused.

### Example 3: Making a requests call with explicit verification

```python
import requests

try:
    r = requests.get(
        "https://www.example.com/",
        timeout=5,
        verify=True,
    )
    print("Status:", r.status_code)
except requests.exceptions.SSLError as exc:
    print("Certificate or TLS error:", exc)
```

Purpose: `verify=True` tells requests to validate the certificate chain and hostname. This is the default, but stating it makes intent clear. The exception handler shows how failures appear.

Prerequisites: Python 3.11, requests, and access to the target.

Expected output is illustrative: `Status: 200` for a valid certificate or an error message for a mismatch.

Security implications: never set `verify=False` in production. It disables authentication and enables man-in-the-middle attacks. In a lab with a private certificate authority, pass the path to your CA bundle instead.

Common errors: an `SSLError` with a hostname mismatch means the certificate does not cover the name used in the URL.

Verification: compare behavior with and without a custom CA bundle in the lab.

## Advanced Topics

Key exchange and authentication are separate concerns. TLS 1.3 uses ephemeral Diffie-Hellman for key agreement, which gives forward secrecy, and digital signatures for authentication. This separation means that stealing the server's long-term private key later does not decrypt past sessions, as long as the ephemeral keys were discarded.

Session resumption lets a client reuse a previous secret to shorten the handshake. In TLS 1.3, this uses pre-shared keys. It reduces latency but must be implemented carefully to avoid replay issues.

Post-quantum TLS is an active area. Large quantum computers could break current public-key algorithms. Hybrid key exchange combines a classical algorithm with a post-quantum one so that security holds if either remains strong. Both browsers and servers are deploying these schemes gradually.

There are trade-offs. Stronger algorithms can increase CPU cost and message size. 0-RTT reduces latency but adds replay risk. Forward secrecy requires careful key management. Security engineering balances these against threat models.

## Common Misconceptions

- Misconception: TCP provides encryption. Correction: TCP provides reliable delivery only. TLS adds encryption and authentication.
- Misconception: TLS 1.3 has no handshake. Correction: it has a shorter handshake, typically one round trip, with early data as an option.
- Misconception: any HTTPS page is trustworthy. Correction: TLS authenticates the server name, not the honesty of the content.
- Misconception: a certificate proves the site is safe. Correction: it proves control of a name, not absence of vulnerabilities.

## Worked Scenario: A Handshake That Fails

A student connects a lab browser to `https://lab.example.test`. DNS returns an address, and TCP completes a three-way handshake in three segments. The browser then sends a ClientHello listing TLS 1.3, several cipher suites, an Elliptic Curve Diffie-Hellman Ephemeral key share, and the Server Name Indication `lab.example.test`.

The server replies with a ServerHello and its own key share. Both sides compute the same shared secret. The server sends a certificate for `lab.example.test`, a CertificateVerify message signed with the corresponding private key, and a Finished message. The browser checks four things: the chain leads to a trusted certificate authority, the certificate is not expired, its purpose allows server authentication, and its subject matches the requested hostname. Suppose the certificate was issued for `dev.example.test` instead. The hostname check fails. The browser aborts the connection and shows a warning before any HTTP request is sent.

Now consider a different failure. An attacker on the network strips the `s` from the URL and redirects the user to plain HTTP. If the site has sent a Strict Transport Security policy earlier, the browser refuses the downgrade and upgrades the link back to HTTPS before connecting. If no policy exists, the browser connects over plain HTTP and the attacker can read the request.

Finally, consider an attacker who deletes the Forward Secrecy property by forcing a static key exchange. Modern TLS 1.3 removes static RSA key exchange, so this is not possible with a compliant implementation. An older TLS 1.2 server that permits static RSA would allow an attacker who records traffic and later steals the server key to decrypt past sessions. This is why protocol version configuration is a security decision, not only a performance choice.

## Summary

A browser builds a secure path in three stages: DNS resolution, a TCP three-way handshake, and a TLS handshake. TCP supplies reliability and ordering. TLS 1.3, currently specified by RFC 9846 which obsoletes RFC 8446, authenticates the server and derives ephemeral keys. Attacks target forged replies, weak versions, downgrades, and broken certificate checks. Use modern versions, validate certificates, enable HSTS, and protect against connection floods. The next note shows how these pieces fit into a full deployment.

## References

- [TCP Specification](https://www.rfc-editor.org/rfc/rfc9293) — J. Postel and successors, RFC 9293 — RFC Editor. Accessed 2026-11-26.
- [The TLS Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246) — T. Dierks and E. Rescorla, RFC 5246 — RFC Editor. Accessed 2026-11-26.
- [The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — E. Rescorla, RFC 8446 — RFC Editor, 2018. Accessed 2026-11-26.
- [TLS 1.3 current specification](https://www.rfc-editor.org/rfc/rfc9846) — RFC 9846 — RFC Editor, July 2026. Accessed 2026-11-26.
- [Deprecating TLS 1.0 and TLS 1.1](https://www.rfc-editor.org/rfc/rfc8996) — K. Moriarty and S. Farrell, RFC 8996 — RFC Editor. Accessed 2026-11-26.
- [Recommendations for Secure Use of TLS and DTLS](https://www.rfc-editor.org/rfc/rfc9325) — Y. Sheffer et al., RFC 9325 — RFC Editor. Accessed 2026-11-26.
- [OpenSSL s_client documentation](https://docs.openssl.org/master/man1/openssl-s_client/) — The OpenSSL Project. Accessed 2026-11-26.
