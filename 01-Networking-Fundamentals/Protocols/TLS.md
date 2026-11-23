---
title: Transport Layer Security (TLS)
aliases:
  - TLS
  - TLS 1.3
  - TLS 1.2
tags:
  - networking
  - protocols
  - security
  - cryptography
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Transport Layer Security (TLS)

> [!info]+ Key idea
>
> TLS is a security protocol that sits between an application and a reliable transport such as TCP. It turns an ordinary data stream into a secure channel with three guarantees: the peer is who it claims to be, nobody else can read the data, and nobody can change the data without detection. TLS does not define a port or an application; it protects applications such as [[HTTP]], [[SMTP]], [[IMAP]], and [[SSH]]-adjacent services that choose to use it.

> [!important]+ Where this note sits in the series
>
> TLS is not one of the protocols in the original Module 03 list, but it is referenced by many notes because [[HTTPS]], [[SMTP]], [[IMAP]], [[POP3]], FTPS, and modern VPNs depend on it. Its datagram sibling is [[DTLS]]. Read [[TCP]] and [[OSI-Model]] first if you have not already; this note assumes you know what a port, a socket, and a layer are.

---

## 1. The Problem TLS Solves

Imagine you send a password across the internet. Without protection, the bytes travel through many devices you do not control: your home router, your internet service provider, backbone routers, and the server's hosting provider. Any device on that path can do three things.

- It can read the bytes. This is an eavesdropping attack, also called passive observation or sniffing.
- It can change the bytes. For example, it can replace a bank account number in a form. This is tampering.
- It can pretend to be the server. It can answer your request itself and collect the password. This is impersonation, a form of man-in-the-middle (MITM) attack, where an attacker secretly relays or substitutes communication between two parties.

TLS is designed to stop all three. The name Transport Layer Security is slightly misleading: it was originally called Secure Sockets Layer (SSL), and it lives logically between the application layer and the transport layer, not inside the transport layer itself. The current standard is TLS 1.3, defined in RFC 8446 (August 2018). TLS 1.2, defined in RFC 5246 (2008), is still widely deployed and remains safe when configured according to current guidance.

> [!warning]+ SSL is dead
>
> SSL version 2 and SSL version 3 are prohibited by current best practice (RFC 9325, RFC 6176, RFC 7568). TLS 1.0 and TLS 1.1 are also deprecated (RFC 8996). If you see "SSL" in a product name or a configuration option such as `ssl_protocols`, it usually means TLS. Do not treat the word SSL as a sign that the protocol is obsolete; treat the negotiated version as the deciding factor.

---

## 2. The Security Goals

RFC 8446 states three primary properties of the secure channel.

- Authentication. The server is always authenticated. The client is optionally authenticated. Authentication normally uses a digital certificate (an electronic document that binds a public key to an identity), or a pre-shared key (a secret already known to both sides, shortened to PSK).
- Confidentiality. After the handshake, only the two endpoints can read the data. TLS does not hide the length or timing of records by default, although padding can make length analysis harder.
- Integrity. Any change to the data in transit is detected. An attacker cannot modify a record and make it look valid.

TLS 1.3 adds or strengthens several properties that matter in practice.

- Forward secrecy. Also called perfect forward secrecy (PFS), this means that if an attacker steals the server's long-term private key today, they still cannot decrypt traffic recorded in the past. TLS 1.3 achieves this by removing static key exchange and requiring ephemeral (short-lived) Diffie-Hellman or elliptic-curve Diffie-Hellman key exchange.
- Downgrade protection. The protocol makes it detectable if an attacker forces the peers to use an older, weaker version.
- Replay protection for ordinary data. Each connection uses fresh random values and sequence numbers, so captured records cannot be replayed into a new connection. The exception is 0-RTT early data, discussed later.
- Key confirmation. The Finished message proves that both sides derived the same keys and that the handshake was not altered.

> [!note]+ What TLS does not do
>
> TLS does not hide your IP address, the destination IP address, or (in most deployments) the hostname, because [[DNS]] lookups and the Server Name Indication extension reveal it. TLS does not protect data before it reaches TLS or after it leaves TLS at the other end. It also does not make the application secure: an vulnerable web application is still vulnerable over HTTPS.

---

## 3. Where TLS Is Used

TLS is application-protocol independent. The application decides how to start a TLS connection, and TLS knows nothing about HTTP methods or mail headers.

| Use case | How TLS is invoked | Typical port | Relevant note |
|---|---|---|---|
| Web browsing | HTTPS, HTTP inside TLS | 443 | [[HTTPS]], [[HTTP]] |
| Mail submission and retrieval | STARTTLS upgrade, or implicit TLS on a separate port | 25, 587, 465, 143, 993, 110, 995 | [[SMTP]], [[IMAP]], [[POP3]] |
| File transfer | FTPS (explicit or implicit) | 21, 990 | [[FTP]] |
| Secure shell family | SSH uses its own protocol, not TLS, but SFTP rides on SSH | 22 | [[SSH]], [[SFTP]] |
| DNS over TLS | DNS messages inside TLS | 853 | [[DNS]] |
| VPNs and remote access | TLS-based VPN products, sometimes DTLS for the data channel | varies | [[VPN-Services]], [[DTLS]] |
| QUIC and HTTP/3 | QUIC reuses the TLS 1.3 handshake but replaces the TLS record layer | UDP 443 | [[UDP]], [[HTTP]] |

> [!important]+ Ports belong to the application, not to TLS
>
> There is no "TLS port." Port 443 is the convention for HTTPS because the application assigned it that port. TLS itself can protect a connection on any port. This is the same principle explained in [[Ports-and-Port-Numbers]].

---

## 4. History and Version Timeline

Understanding the timeline explains why many design decisions exist.

| Year | Version | Specification | Status and reason it matters |
|---|---|---|---|
| 1994 | SSL 1.0 | Never published | Internal to Netscape; abandoned due to serious flaws. |
| 1995 | SSL 2.0 | Not an RFC | First public version. Insecure: weak message authentication, no protection against downgrade, same key for authentication and encryption. Prohibited by RFC 6176. |
| 1996 | SSL 3.0 | RFC 6101 | Major redesign. Introduced the record and handshake structure still recognizable today. Vulnerable to POODLE; prohibited by RFC 7568. |
| 1999 | TLS 1.0 | RFC 2246 | First IETF standard, based on SSL 3.0 but with stronger pseudorandom functions and alerts. Deprecated by RFC 8996. |
| 2006 | TLS 1.1 | RFC 4346 | Added explicit initialization vectors for CBC mode and better padding checks. Deprecated by RFC 8996. |
| 2008 | TLS 1.2 | RFC 5246 | Added SHA-256, authenticated encryption modes, and extensible signature/hash negotiation. Still supported and safe when configured properly. |
| 2018 | TLS 1.3 | RFC 8446 | Complete overhaul: removed legacy algorithms, encrypted almost all of the handshake, added 0-RTT, PSK resumption, and HKDF-based key derivation. This is the current version. |

> [!note]+ Why the version numbers jump in packet captures
>
> TLS 1.3 records carry a legacy version field of `0x0303`, which is the TLS 1.2 value, for compatibility with old middleboxes. The real version is negotiated in the `supported_versions` extension. If you look only at the record version in Wireshark, a TLS 1.3 connection can appear to be TLS 1.2. Check the handshake extension instead.

---

## 5. TLS in the Protocol Stack

The diagram below shows where TLS sits for a normal HTTPS request. Each box uses the service of the box below it.

```mermaid
flowchart TD
    A["Application data: HTTP request or mail command"] --> B["TLS: handshake, record protection, alerts"]
    B --> C["TCP: reliable ordered byte stream"]
    C --> D["IP: addressing and routing"]
    D --> E["Ethernet or Wi-Fi: local link frames"]
```

The important consequences of this position are:

- TLS sees a byte stream, not messages. It does not know where an HTTP request begins or ends. The application hands data to TLS, and TLS breaks it into records.
- TCP handles reliability, ordering, and retransmission for TLS. TLS does not need to implement those functions. This is exactly why [[DTLS]] had to be invented for UDP.
- The application must explicitly start TLS. Some protocols use a separate TLS-only port (HTTPS on 443). Others start in plaintext and upgrade with a command such as STARTTLS ([[SMTP]] on 587). The upgrade pattern has a weakness: an attacker can strip the upgrade command if the initial negotiation is not protected. RFC 9325 recommends TLS-only ports and strict transport policies where possible; for the web this is HSTS.

---

## 6. TLS Architecture

TLS has two main sub-protocols, plus two supporting ones.

- The handshake protocol authenticates the peers, negotiates the version and cryptographic algorithms, and establishes shared secrets. It is described in Section 4 of RFC 8446.
- The record protocol takes data from the application, fragments it into records, protects each record independently, and transmits them. It is described in Section 5 of RFC 8446.
- The alert protocol reports errors and signals closure. Alerts are described in Section 6.
- The change cipher spec message exists in TLS 1.2 to signal a switch to newly negotiated keys. TLS 1.3 removes it from the protocol logic and only sends a compatibility-mode copy in some situations so that old middleboxes do not break the connection.

```mermaid
flowchart TD
    subgraph TLS["TLS secure channel"]
        HS["Handshake protocol: authenticate, negotiate, derive keys"]
        REC["Record protocol: fragment, encrypt, authenticate"]
        AL["Alert protocol: errors and close_notify"]
        CCS["ChangeCipherSpec: TLS 1.2 only"]
    end
    APP["Application protocol"] --> HS
    APP --> REC
    HS --> REC
    AL --> REC
    CCS --> REC
    REC --> TCP["TCP"]
```

The handshake runs first. Once it finishes, the record protocol carries application data using the keys the handshake produced. The keys are direction-specific: the client and the server each have their own traffic secrets, so the same key is never used for both directions.

---

## 7. The Record Layer

### 7.1 Structure

A TLS record has a small header followed by a payload. In TLS 1.2 the header exposes the content type and version. In TLS 1.3 most records look like application data on the outside, even when they carry handshake messages, because the real content type is encrypted.

| Field | Size | TLS 1.2 meaning | TLS 1.3 meaning |
|---|---|---|---|
| Content type | 1 byte | 20 ChangeCipherSpec, 21 Alert, 22 Handshake, 23 Application Data | 23 for all protected records; handshake and alerts are hidden inside |
| Legacy record version | 2 bytes | `0x0303` for TLS 1.2 | `0x0303` for compatibility; ignored |
| Length | 2 bytes | Length of the fragment, at most 2^14 bytes | Length of the encrypted record, at most 2^14 + 256 bytes |
| Fragment / encrypted record | variable | Plaintext or encrypted data | AEAD-protected ciphertext including an authentication tag |

The maximum plaintext fragment is 2^14 bytes, which equals 16384 bytes or 16 KiB. This limit exists because older compression and MAC schemes were designed around it, and because it bounds memory use in implementations. A large HTTP response is therefore split into many TLS records.

A protected TLS 1.3 record contains the encrypted payload, an inner content type appended after the plaintext, optional padding, and an authentication tag from an AEAD cipher. AEAD stands for authenticated encryption with associated data: one algorithm provides both confidentiality and integrity, which avoids the classic mistake of combining encryption and a MAC incorrectly.

### 7.2 Per-Record Nonces

AEAD ciphers require a nonce, a number used once, for every record. Reusing a nonce with the same key can be catastrophic for AES-GCM. TLS 1.3 derives a per-record nonce by XOR-ing the sequence number with an initialization vector from the traffic key. Because the sequence number increments for every record in each direction, the nonce never repeats within the key's lifetime.

TLS 1.2 using AES-GCM also uses an explicit nonce in each record, derived partly from the record sequence number. The older CBC mode used an explicit IV. This history is why old CBC implementations had problems such as BEAST, discussed later.

> [!important]+ Key usage limits
>
> No AEAD key can safely protect unlimited data. RFC 8446 Section 5.5 gives limits; for AES-GCM the confidentiality limit is roughly 2^24.5 records. TLS 1.3 sends a KeyUpdate message to rotate traffic keys before the limit. RFC 9325 recommends the same 2^24.5 record limit for TLS 1.2 AES-GCM. If a connection carries very large volumes, key rotation is a real operational requirement, not a theoretical detail.

---

## 8. The Handshake

The handshake is the most important part of TLS to understand, because almost every TLS attack targets it.

### 8.1 What the Handshake Must Achieve

1. Agree on a protocol version.
2. Agree on a cipher suite (the algorithms for key exchange, encryption, and hashing).
3. Exchange key shares and derive shared secrets.
4. Authenticate the server, and optionally the client.
5. Prove that neither side was tricked into different parameters (transcript integrity).

The handshake transcript is the complete ordered list of handshake messages. Both sides compute a hash over it. The Finished message is a MAC over that hash, which is why any tampering with earlier messages is detected.

### 8.2 TLS 1.2 Full Handshake

The TLS 1.2 handshake needs two round trips before application data can flow. A round trip is the time for a packet to travel to the other side and back.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello: versions, cipher suites, random, extensions
    S->>C: ServerHello: chosen version, suite, random
    S->>C: Certificate
    S->>C: ServerKeyExchange (for ECDHE/DHE)
    S->>C: ServerHelloDone
    C->>S: ClientKeyExchange (client key share)
    C->>S: ChangeCipherSpec
    C->>S: Finished
    S->>C: ChangeCipherSpec
    S->>C: Finished
    C->>S: Application Data
    S->>C: Application Data
```

Step by step:

1. ClientHello. The client lists the TLS versions it supports, the cipher suites it accepts, a 32-byte random value, and extensions such as SNI and ALPN. For ECDHE it also sends a key share in an extension.
2. ServerHello. The server picks one version and one cipher suite and sends its own random value.
3. Certificate. The server sends its X.509 certificate chain, including intermediate certificates. This is typically the largest part of the handshake.
4. ServerKeyExchange. Needed for ephemeral key exchange, because the certificate's public key alone does not contain the ephemeral parameters. The server signs these parameters with its long-term private key so the client knows they are genuine.
5. ServerHelloDone. The server has finished its first flight of messages.
6. ClientKeyExchange. The client sends its own ephemeral key share.
7. Both sides compute the premaster secret, then the master secret, then session keys.
8. ChangeCipherSpec. A one-byte message announcing that subsequent records are protected with the new keys. It is a historical artifact of the SSL design.
9. Finished. A MAC over the transcript using the new keys. This is the first protected message and proves the keys match.
10. Application data can now flow.

> [!note]+ Static RSA in TLS 1.2
>
> An older TLS 1.2 mode used RSA key transport: the client encrypted the premaster secret with the server's RSA public key, and the server decrypted it. This mode has no forward secrecy, because whoever steals the server's private key can decrypt every recorded session. TLS 1.3 removes it entirely, and RFC 9325 says implementations should not negotiate static RSA in TLS 1.2.

### 8.3 TLS 1.3 Full Handshake

TLS 1.3 reduces the handshake to one round trip and encrypts everything after ServerHello. RFC 8446 Figure 1 shows the canonical flow, reproduced here as a sequence diagram.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello + key_share + signature_algorithms + supported_versions
    S->>C: ServerHello + key_share + selected version
    Note over C,S: Keys derived here; everything below is encrypted
    S->>C: EncryptedExtensions
    S->>C: CertificateRequest (optional)
    S->>C: Certificate + CertificateVerify
    S->>C: Finished
    C->>S: Certificate + CertificateVerify (if requested)
    C->>S: Finished
    C->>S: Application Data
    S->>C: Application Data
```

What changed and why it matters:

- The client sends its key share in the first message instead of waiting. That removes one round trip.
- The client advertises versions in the `supported_versions` extension instead of the legacy version field. This fixes broken server implementations that mishandled version negotiation.
- The server's certificate, signature, and Finished message are all encrypted using keys derived from the key exchange. A passive observer cannot capture the certificate or even learn which certificate was used. This is a major privacy improvement over TLS 1.2.
- EncryptedExtensions carries extensions that do not affect key establishment, such as ALPN and SNI-related responses, so they are no longer visible.
- CertificateVerify is a signature over the transcript using the endpoint's private key. It is what actually proves possession of the certificate's private key.
- Finished is a MAC over the transcript. It provides key confirmation and detects tampering.
- ChangeCipherSpec is gone from the logic. A dummy copy may still appear for middlebox compatibility.

### 8.4 HelloRetryRequest

If the client's first key share uses a group the server does not support, the server does not abort. It sends a HelloRetryRequest naming the group it prefers. The client sends a new ClientHello with the correct key share, and the handshake continues. The transcript includes both ClientHello messages and the HelloRetryRequest, so an attacker cannot exploit the retry to change the negotiated parameters.

This message is also reused by [[DTLS]] 1.3 as part of its cookie exchange for denial-of-service protection.

### 8.5 Resumption and 0-RTT

A full handshake costs CPU time and round trips. TLS lets a client and server reuse state from a previous connection through a pre-shared key. The server sends a NewSessionTicket message after the first handshake. On a later connection, the client offers that ticket as a PSK identity.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: Earlier connection issued a NewSessionTicket / PSK
    C->>S: ClientHello + pre_shared_key + key_share
    S->>C: ServerHello + pre_shared_key + key_share (optional)
    S->>C: EncryptedExtensions + Finished
    C->>S: Finished
    C->>S: Application Data
```

Combining the PSK with a fresh ECDHE share gives both speed and forward secrecy. RFC 9325 recommends that servers select the `psk_dhe_ke` mode and respond with a key share, at least periodically.

0-RTT early data goes further: the client sends application data in its very first flight, encrypted under a key derived from the PSK. This removes handshake latency entirely for that data. It also has two serious weaknesses stated plainly in RFC 8446 Section 2.3.

- Early data is not forward secret, because its key comes only from the PSK and not from a fresh key exchange.
- Early data has no replay guarantee between connections. An attacker who records the first flight can replay it, and the server may process the same request twice.

> [!warning]+ When 0-RTT is dangerous
>
> Never use 0-RTT for non-idempotent actions such as transferring money, changing a password, or posting a message. RFC 9325 says applications must avoid 0-RTT unless their specification explicitly explains when it is safe. HTTP guidance is in RFC 8470. Servers can limit replay with single-use tickets, client hello recording, or freshness checks, but no mechanism is perfect.

---

## 9. Authentication and Certificates

### 9.1 What a Certificate Contains

A certificate is a signed data structure, normally following the X.509 standard (RFC 5280). The important fields are:

- Subject: who the certificate identifies, such as `www.example.com`.
- Issuer: who signed it, such as a certificate authority (CA).
- Subject Alternative Name (SAN): the list of DNS names, IP addresses, or other identities the certificate is valid for. Modern validation uses the SAN, not the old Common Name field.
- Public key: the key whose private half the server holds.
- Validity period: not before and not after dates.
- Signature algorithm and signature: the issuer's proof that it signed these fields.
- Key usage and extended key usage: what the key may be used for, such as server authentication or client authentication.
- Serial number and extensions, including Authority Key Identifier and Subject Key Identifier that help build the chain.

### 9.2 The Chain of Trust

A browser does not trust your server's certificate directly. It trusts a small set of root CA certificates preinstalled in the operating system or browser. The server sends a chain leading from its leaf certificate up to a root.

```mermaid
flowchart TD
    ROOT["Root CA certificate: preinstalled and self-signed"] --> INT["Intermediate CA certificate: signed by root"]
    INT --> LEAF["Leaf / end-entity certificate: signed by intermediate"]
    LEAF --> SITE["Web server holds the matching private key"]
```

When the client validates the chain it checks:

1. Each signature, from the leaf up to a trusted root.
2. That every certificate is within its validity period.
3. That the hostname in the URL matches an entry in the leaf certificate's SAN.
4. That key usage and extended key usage permit the intended purpose.
5. That no certificate in the chain has been revoked, using certificate revocation lists (CRLs) or the Online Certificate Status Protocol (OCSP). OCSP stapling lets the server deliver a time-stamped revocation status from the CA, which is faster and more private than the client contacting the CA directly.
6. That basic constraints prevent an end-entity certificate from acting as a CA.

> [!important]+ Certificate validation failures are a top cause of outages
>
> An expired leaf certificate, a missing intermediate, a hostname mismatch, or a chain that ends at an untrusted root all cause a fatal handshake alert. These are configuration errors, not cryptographic failures. When debugging, look at the actual chain the server sends, not just the certificate file on disk.

### 9.3 Certificate Types and Ecosystem

- Validation levels. Domain Validation (DV) proves control of a domain. Organization Validation (OV) and Extended Validation (EV) add identity checks about the organization. Browsers no longer give EV a prominent green bar, but the validation process still matters for high-risk sites.
- Wildcard certificates. A SAN of `*.example.com` covers one label, so it matches `shop.example.com` but not `a.b.example.com`.
- Certificate Transparency (CT). CAs log issued certificates to public, append-only logs. Browsers require Signed Certificate Timestamps for publicly trusted certificates. CT makes mis-issued certificates detectable.
- CAA records. A [[DNS]] CAA record says which CA is allowed to issue certificates for a domain. It is a defensive control against mis-issuance.
- ACME. The Automated Certificate Management Environment protocol, used by Let's Encrypt and others, automates issuance and renewal.
- Pinning. HTTP Public Key Pinning (HPKP) was deprecated because it could lock users out permanently. Certificate Transparency and CAA are the modern substitutes.
- Mutual TLS (mTLS). The server also requests and validates a client certificate. This is common in service-to-service communication and zero-trust architectures. It is stronger than a password because possession of the private key is required.

---

## 10. Key Exchange, Forward Secrecy, and Key Derivation

### 10.1 Key Exchange Methods

- RSA key transport (TLS 1.2 only, now discouraged). The client encrypts a secret with the server's RSA public key. No forward secrecy.
- DHE. Ephemeral Diffie-Hellman over finite fields. Provides forward secrecy but is computationally heavier and historically fragile. RFC 9325 recommends avoiding `TLS_DHE_*` suites in TLS 1.2 because of issues such as the Raccoon attack and poor parameter negotiation.
- ECDHE. Ephemeral elliptic-curve Diffie-Hellman. Provides forward secrecy with small keys and good performance. X25519 and NIST P-256 are the common groups. TLS 1.3 supports only ephemeral key exchange, so every public-key-based TLS 1.3 handshake has forward secrecy.
- PSK. A pre-shared key establishes the connection, optionally combined with ECDHE. Used for resumption and for some constrained environments.

### 10.2 The Key Schedule

TLS 1.3 replaces the old PRF with HKDF, the HMAC-based Extract-and-Expand Key Derivation Function (RFC 5869). HKDF works in two conceptual stages:

- Extract takes the input keying material, which may include an ECDHE shared secret and a PSK, and produces a fixed-length pseudorandom key.
- Expand takes that key and a label, and produces the specific secrets the protocol needs.

The TLS 1.3 key schedule produces separate secrets for early data, handshake traffic, application traffic, resumption, and exporters. Separation matters because compromise of one secret should not reveal the others.

An exporter is a function that lets an application derive additional keys from the TLS connection's unique state. It is used by protocols that want to bind their own security to the TLS channel, such as DTLS-SRTP keying. RFC 8446 Section 7.5 and RFC 5705 define exporters.

KeyUpdate is the TLS 1.3 mechanism for rotating application traffic keys during a long-lived connection. Each update derives the next generation of traffic secrets from the current ones, which gives post-compromise security after the attacker's access ends.

---

## 11. Cipher Suites

### 11.1 How Names Work

A TLS 1.2 cipher suite name describes four things:

`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`

- `ECDHE`: key exchange algorithm.
- `RSA`: authentication algorithm, meaning the server's certificate key type.
- `AES_128_GCM`: record encryption algorithm and key length.
- `SHA256`: hash used for the PRF and handshake MACs.

TLS 1.3 simplifies this. The suite name contains only the AEAD algorithm and hash: `TLS_AES_128_GCM_SHA256`, `TLS_AES_256_GCM_SHA384`, `TLS_CHACHA20_POLY1305_SHA256`, and (for constrained cases) `TLS_AES_128_CCM_SHA256` and `TLS_AES_128_CCM_8_SHA256`. Key exchange and authentication are negotiated separately in extensions.

### 11.2 Recommended and Deprecated Algorithms

RFC 9325 gives the current deployment guidance.

| Algorithm family | Status | Reason |
|---|---|---|
| AES-GCM | Recommended | AEAD, widely supported, hardware acceleration common |
| ChaCha20-Poly1305 | Recommended | AEAD, fast on devices without AES hardware |
| AES-CCM | Acceptable in constrained devices | AEAD, used in IoT profiles |
| CBC modes (AES-CBC, 3DES-CBC) | Avoid | History of padding oracle attacks (BEAST, Lucky13, Sweet32) |
| RC4 | Prohibited | RFC 7465, statistical biases |
| NULL encryption | Prohibited | No confidentiality |
| Export ciphers (40/56-bit) | Prohibited | Trivially breakable |
| MD5, SHA-1 signatures | Prohibited | Collision attacks |
| Static RSA key exchange | Avoid | No forward secrecy |

> [!note]+ 3DES and effective strength
>
> Triple DES uses three 56-bit keys, giving a nominal 168-bit key, but meet-in-the-middle attacks reduce its effective strength to about 112 bits. Combined with small 64-bit blocks, this makes it unsafe for large volumes. This is why "3DES is 168-bit" is a misleading claim.

---

## 12. Important Extensions

Extensions are optional blocks in ClientHello and ServerHello that add capability without changing the base protocol.

| Extension | Purpose | Security note |
|---|---|---|
| `server_name` (SNI) | Tells the server which hostname the client wants, allowing multiple sites on one IP | Leaks the destination hostname to observers; Encrypted Client Hello is the emerging fix |
| `supported_versions` | Real TLS version negotiation in TLS 1.3 | Needed because the legacy version field is fixed for compatibility |
| `signature_algorithms` | Lists acceptable signature and hash combinations | Prevents use of SHA-1 and other weak signatures |
| `supported_groups` and `key_share` | Lists and carries ECDHE/DHE groups | Ignoring this can force a HelloRetryRequest and an extra round trip |
| `application_layer_protocol_negotiation` (ALPN) | Selects `h2`, `http/1.1`, and so on during the handshake | RFC 9325 requires strict enforcement to prevent cross-protocol attacks such as ALPACA |
| `status_request` | Requests OCSP stapling | Improves revocation checking speed and privacy |
| `pre_shared_key` | Resumption and 0-RTT | Must be managed carefully to preserve forward secrecy |
| `early_data` | Requests 0-RTT | See the warnings in Section 8.5 |
| `compress_certificate` | Compresses large certificate chains | Does not reintroduce CRIME because it is not TLS-level compression of application data |
| `cookie` | Stateless retry data | Used by [[DTLS]] for amplification defense |

---

## 13. Alerts

Alerts are two-byte messages: one byte for level and one for description. Levels are `warning` (1) and `fatal` (2). A fatal alert terminates the connection immediately.

| Alert | Level | Meaning |
|---|---|---|
| `close_notify` (0) | warning | Normal end of the TLS session; prevents truncation attacks |
| `unexpected_message` (10) | fatal | A message arrived in the wrong order |
| `bad_record_mac` (20) | fatal | Integrity check failed |
| `record_overflow` (22) | fatal | Record exceeded the maximum length |
| `handshake_failure` (40) | fatal | No acceptable parameters could be agreed |
| `bad_certificate` (42) | fatal | Certificate was malformed or invalid |
| `unsupported_certificate` (43) | fatal | Certificate type is not supported |
| `certificate_expired` (45) | fatal | Certificate is outside its validity period |
| `certificate_unknown` (46) | fatal | Some other problem prevented validation |
| `illegal_parameter` (47) | fatal | A field had an incorrect value |
| `unknown_ca` (48) | fatal | Issuer not trusted |
| `protocol_version` (70) | fatal | Version not supported |
| `decrypt_error` (51) | fatal | A handshake cryptographic check failed |
| `unrecognized_name` (112) | warning or fatal | SNI hostname not recognized |
| `no_application_protocol` (120) | fatal | No common ALPN protocol |

> [!tip]+ Reading alerts in Wireshark
>
> A fatal alert near the end of a handshake usually explains the connection failure. `unknown_ca` points to a trust or missing-intermediate problem. `handshake_failure` usually means no shared cipher suite or version. Inspect the ClientHello and ServerHello to see what each side offered.

---

## 14. Notable Attacks and Why They Matter

This table is a defensive catalogue. Attack names are included so you can recognize them in reports and configuration scanners. Do not use them against systems you do not own.

| Attack | Years | Root cause | Modern mitigation |
|---|---|---|---|
| SSL stripping | 2009 | Application starts in plaintext and an attacker removes the upgrade attempt | HSTS, MTA-STS, TLS-only ports, strict local policy (RFC 9325) |
| BEAST | 2011 | TLS 1.0 CBC used a predictable IV derived from prior ciphertext | TLS 1.1+ explicit IVs; preferably AEAD |
| CRIME | 2012 | TLS-level compression leaked secrets through compressed length | TLS compression disabled; removed in TLS 1.3 |
| BREACH | 2013 | HTTP compression leaks secrets when attacker can inject content | Disable HTTP compression for sensitive responses; CSRF tokens with per-request masking |
| Heartbleed | 2014 | OpenSSL heartbeat extension read past buffer, leaking server memory | Patch; CVE-2014-0160; reissue keys and certificates after patching |
| POODLE | 2014 | SSLv3 padding was not validated | Disable SSLv3 (RFC 7568) |
| FREAK | 2015 | Forced export-grade RSA keys | Disable export suites (RFC 9325) |
| Logjam | 2015 | 1024-bit DH groups and downgrade to export DH | Use 2048-bit or larger DH, or ECDHE; RFC 7919 groups |
| DROWN | 2016 | Old SSLv2 implementation on shared key allowed cross-protocol attack | Disable SSLv2 everywhere |
| Lucky 13 | 2013 | Timing variation in CBC padding check | AEAD; constant-time implementations |
| SWEET32 | 2016 | 64-bit block ciphers leak after enough data | Disable 3DES and RC4 |
| ROBOT | 2017 | Bleichenbacher-style RSA padding oracle | Remove static RSA, use ECDHE |
| Raccoon | 2020 | Timing leak in DHE exponent reuse | Prefer ECDHE; RFC 9325 discourages `TLS_DHE_*` |
| ALPACA | 2021 | Multiple services on one certificate allow cross-protocol confusion | Strict ALPN and SNI validation; consistent server configurations |
| Triple handshake | 2014 | Session parameters not bound to the master secret | `extended_master_secret` extension (RFC 7627) |

> [!important+] Where TLS 1.3 stands
>
> TLS 1.3 removes the cryptographic causes of most of these attacks: no CBC, no RC4, no compression, no static RSA, no custom DHE groups, no renegotiation, and encrypted handshake messages. Configuration mistakes and application-level issues remain, so TLS 1.3 is not a substitute for correct deployment.

---

## 15. Secure Configuration Checklist

1. Prefer TLS 1.3. Keep TLS 1.2 for interoperability, and disable everything older.
2. Use AEAD suites only: AES-GCM or ChaCha20-Poly1305. In TLS 1.2, prefer ECDHE with RSA or ECDSA authentication.
3. Use at least 2048-bit RSA keys or a modern elliptic curve such as X25519 or P-256. Use SHA-256 or stronger signatures.
4. Disable TLS compression and all renegotiation in TLS 1.2. Require `renegotiation_info` and `extended_master_secret`.
5. Rotate session ticket encryption keys regularly. RFC 9325 suggests weekly rotation and ticket lifetimes about half the key lifetime.
6. Enable OCSP stapling. Use short-lived certificates and automate renewal with ACME.
7. Publish CAA records and monitor Certificate Transparency logs.
8. For web, enable HSTS. Consider HSTS preloading only after you are certain every subdomain can support HTTPS.
9. Enforce ALPN and SNI consistently across all services sharing a hostname.
10. Decide an explicit 0-RTT policy. Disable it unless your application specification handles replay.
11. Monitor handshake failures and alert types. Use external scanners such as testssl.sh or SSL Labs to audit the public surface.
12. Protect private keys with hardware security modules or restricted file permissions, and plan for revocation if they leak.

Example nginx configuration, with each directive explained below the block:

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
ssl_prefer_server_ciphers on;
ssl_session_tickets off;
ssl_stapling on;
ssl_stapling_verify on;
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

- `ssl_protocols` lists the only versions allowed. Older clients will fail to connect, which is intentional.
- `ssl_ciphers` restricts TLS 1.2 to ECDHE with AEAD. TLS 1.3 cipher suites are configured separately in modern nginx and are not affected by this line.
- `ssl_prefer_server_ciphers` lets the server's ordering win instead of the client's.
- `ssl_session_tickets off` disables stateless tickets where the operator cannot rotate ticket keys safely. TLS 1.3 resumption can still work with server-side state, depending on the stack.
- `ssl_stapling` and `ssl_stapling_verify` enable and validate OCSP stapling.
- `add_header Strict-Transport-Security` tells browsers to use HTTPS only for one year and all subdomains. Test subdomains before enabling `includeSubDomains`.

> [!warning]+ Lab context
>
> Apply configuration changes first in a test environment. A wrong TLS configuration can make a production service unreachable. The example above is a starting point, not a universal profile; check your software version and your client population.

---

## 16. Practical Inspection

### 16.1 OpenSSL s_client

`openssl s_client` opens a TLS connection and prints the negotiated parameters. Run these against hosts you own or are authorized to test.

```bash
openssl s_client -connect www.example.com:443 -servername www.example.com -tls1_3
```

- `-connect host:port` specifies the destination.
- `-servername` sets SNI, which is required to reach the correct virtual host on shared infrastructure.
- `-tls1_3` restricts the attempt to TLS 1.3. Replace with `-tls1_2` to test TLS 1.2.

Look for these lines in the output:

- `Protocol : TLSv1.3` confirms the negotiated version.
- `Ciphersuite : TLS_AES_256_GCM_SHA384` shows the selected suite.
- `Verify return code: 0 (ok)` means certificate validation succeeded.
- The certificate chain following the handshake output shows exactly what the server sent.

```bash
echo | openssl s_client -connect www.example.com:443 -servername www.example.com 2>/dev/null | openssl x509 -noout -text
```

This pipes the connection output into `openssl x509` so you can read the leaf certificate fields: subject, issuer, SAN, validity dates, and extensions. The `echo` supplies an immediate end-of-input so the connection closes cleanly.

```bash
curl -v --http1.1 https://www.example.com/
```

`curl -v` shows the TLS handshake lines, ALPN selection, certificate subject and issuer, and the negotiated version. It is often the quickest way to confirm what a real client sees.

### 16.2 Wireshark

Use the display filter `tls` to show TLS packets. Older Wireshark versions used `ssl` as the protocol name; field names changed from `ssl.*` to `tls.*` in version 3.

| Display filter | What it shows |
|---|---|
| `tls` | All TLS records |
| `tls.handshake.type == 1` | ClientHello messages |
| `tls.handshake.type == 2` | ServerHello messages |
| `tls.handshake.extensions_server_name` | SNI values |
| `tls.alert_message` | Alerts |
| `tls.record.version` | The legacy record version, not the negotiated version |
| `tls.handshake.extensions_supported_version` | The real advertised versions |

What you can observe depends on the version.

- In TLS 1.2 you can read the certificate chain, the cipher suites offered, the SNI, and the handshake messages in the clear. Application data is encrypted.
- In TLS 1.3 only the ClientHello and ServerHello are readable. Everything after ServerHello, including the certificate and ALPN result, is encrypted. The observer still sees record sizes and timing, which can support traffic analysis.

To decrypt in a lab, set the `SSLKEYLOGFILE` environment variable before starting the browser so it writes the TLS secrets to a file. Then in Wireshark go to Edit, Preferences, Protocols, TLS, and set the pre-master secret key log filename to that file. This works only for sessions whose keys the browser logged, and must never be treated as a way to read other people's traffic.

> [!warning]+ Packet captures contain secrets
>
> A capture with key log files can expose passwords and session cookies. Store captures and key logs securely, keep them only as long as needed, and never share them without redaction.

---

## 17. TLS, SSL, HTTPS, and QUIC

These terms are often confused.

- SSL is the old name of the protocol. All versions are deprecated. People still say SSL for historical reasons.
- TLS is the actual protocol. TLS 1.2 and TLS 1.3 are the versions in use.
- HTTPS is HTTP carried over TLS. It is an application-level convention using port 443. See [[HTTPS]].
- QUIC is a transport protocol built on UDP that reuses the TLS 1.3 handshake for authentication and key exchange but replaces the TLS record layer with its own framed, multiplexed encryption. QUIC is not DTLS and does not use the TLS record protocol. See [[UDP]] and [[HTTP]].

---

## 18. Common Misconceptions

- "TLS uses port 443." False. HTTPS uses 443. TLS can protect traffic on any port.
- "HTTPS means the website is safe." False. It means the connection is protected. The site itself can still be malicious or vulnerable.
- "The padlock means the site is trustworthy." It means the certificate validated for that hostname. DV certificates only prove domain control.
- "TLS 1.3 hides everything." False. IP addresses, SNI in most deployments, packet sizes, and timing remain visible.
- "A certificate encrypts the data." Not directly. The certificate authenticates the server and carries its public key. Encryption uses symmetric session keys established by the handshake.
- "0-RTT is just faster, with no downside." False. It loses forward secrecy and replay protection for the early data.

---

## 19. Security Implications for Defenders

- Terminate TLS where you can inspect and log it, but protect the private keys and the decrypted traffic with the same care as the original data.
- Ensure every server in a load-balanced pool has identical TLS configuration, or an attacker can steer clients to the weakest one. This is exactly the multi-server problem in RFC 9325.
- Monitor for certificate expiry, unexpected certificate changes, and new certificates for your domains in Certificate Transparency logs.
- Track TLS versions and cipher suites in use. Old versions in logs are a finding, not a curiosity.
- Treat TLS handshake failures as a diagnostic signal. A spike in `unknown_ca` or `protocol_version` alerts can indicate an attack, a bad deployment, or a broken client.
- Remember that TLS protects data in transit, not at rest and not inside the endpoint. Malware on either endpoint can read plaintext after decryption.

---

## 20. Summary of Key Facts to Remember

- TLS 1.3 is RFC 8446; TLS 1.2 is RFC 5246; current deployment guidance is RFC 9325.
- TLS provides authentication, confidentiality, and integrity over a reliable stream.
- TLS 1.3 encrypts everything after ServerHello and requires forward secrecy.
- The handshake derives separate keys per direction and per purpose using HKDF.
- Certificates provide identity through a chain of trust and must be validated, including hostname and revocation checks.
- 0-RTT is faster but weaker; use it only when replay is harmless.
- TLS has no port. Applications choose ports.
- [[DTLS]] is the datagram equivalent for UDP-based applications.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [RFC 9325: Recommendations for Secure Use of TLS and DTLS (BCP 195)](https://www.rfc-editor.org/rfc/rfc9325)
- [RFC 5246: The Transport Layer Security (TLS) Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246)
- [RFC 8996: Deprecating TLS 1.0 and TLS 1.1](https://www.rfc-editor.org/rfc/rfc8996)
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280)
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869)
- [RFC 7301: Transport Layer Security (TLS) Application-Layer Protocol Negotiation Extension](https://www.rfc-editor.org/rfc/rfc7301)
- [RFC 6066: Extension Definitions for TLS (including SNI)](https://www.rfc-editor.org/rfc/rfc6066)
- [RFC 8470: Using Early Data in HTTP](https://www.rfc-editor.org/rfc/rfc8470)
- [RFC 6176: Prohibiting Secure Sockets Layer (SSL) Version 2.0](https://www.rfc-editor.org/rfc/rfc6176)
- [RFC 7568: Deprecating Secure Sockets Layer Version 3.0](https://www.rfc-editor.org/rfc/rfc7568)
- [RFC 9001: Using TLS to Secure QUIC](https://www.rfc-editor.org/rfc/rfc9001)
- [RFC 7457: Summarizing Known Attacks on Transport Layer Security (TLS) and Datagram TLS](https://www.rfc-editor.org/rfc/rfc7457)
- [Wireshark User Guide: TLS dissection and decryption](https://www.wireshark.org/docs/wsug_html_chunked/)
