---
title: Datagram Transport Layer Security (DTLS)
aliases:
  - DTLS
  - DTLS 1.3
  - DTLS 1.2
tags:
  - networking
  - protocols
  - security
  - cryptography
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Datagram Transport Layer Security (DTLS)

> [!info]+ Key idea
>
> DTLS is TLS adapted for datagram transport such as [[UDP]]. It gives the same confidentiality, integrity, and authentication as [[TLS]] while preserving the behavior applications expect from UDP: packets may be lost, duplicated, or delivered out of order, and a lost packet is not automatically retransmitted. The current version is DTLS 1.3, defined in RFC 9147 (April 2022).

> [!important]+ QUIC does not use DTLS
>
> QUIC runs over UDP but uses the TLS 1.3 handshake with its own record layer, not DTLS. If you are studying HTTP/3, read [[TLS]] and [[UDP]], not this note. The distinction is explained in Section 3.

---

## 1. Why DTLS Exists

TLS assumes a reliable, ordered byte stream. [[TCP]] provides exactly that: if a segment is lost, TCP retransmits it; if segments arrive out of order, TCP reorders them before handing bytes to the application. TLS exploits this assumption in two ways.

- Its record layer uses an implicit sequence number. Both sides count records, and the count is an input to the integrity check. If record 5 is lost, the receiver's count is wrong when record 6 arrives, so the integrity check fails and TLS kills the connection.
- Its handshake is a lock-step protocol. Messages must arrive in a defined order; any other order is a fatal error.

Those assumptions break completely over [[UDP]]. UDP does not retransmit, does not reorder, and does not guarantee delivery. Many applications still prefer UDP because delay matters more than perfect delivery: voice calls, video streaming, online games, and sensor protocols. Retransmitting an old voice packet after its playout time is useless.

DTLS solves this by making the smallest possible set of changes to TLS. RFC 9147 Section 3 lists four specific problems and their solutions.

| Problem with datagrams | DTLS solution |
|---|---|
| TLS records have an implicit sequence number, so a lost record breaks decryption of all later records | Add an explicit sequence number and epoch to every record |
| The TLS handshake requires strict message order | Add a message sequence number to each handshake message so out-of-order messages can be queued |
| A handshake message can be larger than one datagram | Add fragment offset and fragment length fields so a handshake message can be split across records |
| UDP allows source address spoofing and amplification attacks | Add a stateless cookie exchange that proves the client can receive packets at its claimed address |

> [!note]+ Design philosophy
>
> RFC 9147 says DTLS is deliberately as similar to TLS as possible, to minimize new security invention and to maximize code reuse. Where the RFC does not state a difference, DTLS behaves like TLS. This is why learning [[TLS]] first makes DTLS much easier.

---

## 2. Version History

| Year | Version | Specification | Relationship |
|---|---|---|---|
| 2006 | DTLS 1.0 | RFC 4347 | Defined as a delta from TLS 1.1. Now prohibited by RFC 9325. |
| — | DTLS 1.1 | Never defined | The version number was skipped to align with TLS numbering. |
| 2012 | DTLS 1.2 | RFC 6347 | Defined as a delta from TLS 1.2. Must be supported according to RFC 9325. |
| 2022 | DTLS 1.3 | RFC 9147 | Defined as a delta from TLS 1.3. Obsoletes RFC 6347 and should be preferred. |

An implementation that supports both DTLS 1.2 and 1.3 can interoperate with a DTLS 1.2-only peer by negotiating 1.2, just as TLS implementations fall back to 1.2. Backward compatibility with DTLS 1.0 is possible but not recommended.

---

## 3. Where DTLS Is Used

- WebRTC data channels. The data channel is protected with DTLS, and media is commonly protected separately.
- Real-time telephony. RFC 9147 notes that telephony uses DTLS to establish keys and the Secure Real-time Transport Protocol (SRTP) to protect the media itself. The DTLS-SRTP extension is defined in RFC 5764, with an earlier framework in RFC 5763. This split exists because encrypting each RTP packet with a generic TLS record layer would add too much overhead and would not preserve RTP semantics.
- SIP over UDP. Session Initiation Protocol signaling can use UDP, so DTLS is a natural protection choice.
- CoAP and IoT. Constrained Application Protocol deployments use DTLS, often with the constrained-device profile in RFC 7925 and CCM-based cipher suites.
- VPN remote access. Some TLS-based VPN products use DTLS for the data channel to avoid the performance cost of TCP-over-TCP, where a lost packet triggers two independent retransmission systems.
- Online gaming and streaming. Applications that cannot tolerate TCP's head-of-line blocking use DTLS to protect UDP traffic.

> [!important]+ The QUIC exception
>
> QUIC is a secure transport built over UDP, but it is not DTLS. RFC 9001 specifies that QUIC uses the TLS 1.3 handshake for authentication and key exchange and then uses its own packet protection with QUIC frame formats. The reason is that QUIC needs stream multiplexing and its own loss recovery, which neither TLS nor DTLS records provide.

---

## 4. DTLS Architecture

Like TLS, DTLS has two main layers.

- A handshake protocol that authenticates peers, negotiates parameters, and derives keys.
- A record protocol that protects individual datagrams.

DTLS uses the word association for the shared state between two endpoints, although connection is accepted as a synonym. Each association has an epoch, which identifies one set of cryptographic keys. The epoch starts at zero and increments whenever keys change.

```mermaid
flowchart TD
    APP["Application using UDP"] --> HS["DTLS handshake: authenticate, negotiate, cookie exchange"]
    APP --> REC["DTLS record layer: explicit sequence number, epoch, replay window"]
    HS --> REC
    REC --> UDP["UDP: unordered, unreliable datagrams"]
    UDP --> IP["IP"]
```

---

## 5. The DTLS Record Layer

### 5.1 DTLS 1.2 Record Format

DTLS 1.2 keeps the TLS 1.2 record header and adds two fields.

| Field | Size | Purpose |
|---|---|---|
| Content type | 1 byte | 20 ChangeCipherSpec, 21 Alert, 22 Handshake, 23 Application Data |
| Version | 2 bytes | On-the-wire value `254.253`, written as `{254, 253}` |
| Epoch | 2 bytes | Counter incremented on every cipher state change |
| Sequence number | 6 bytes (48 bits) | Explicit record number, reset to zero at each new epoch |
| Length | 2 bytes | Fragment length, at most 2^14 bytes |
| Fragment | variable | Plaintext or protected data |

The version value is the one's complement of 1.2, chosen so that DTLS and TLS records can be distinguished easily. Future DTLS on-the-wire version numbers decrease while the real version increases, which is a historical oddity worth knowing when reading captures.

### 5.2 DTLS 1.3 Record Format

DTLS 1.3 changes the design more significantly. Encrypted records omit the outer type and version fields and use a variable-length unified header.

The plaintext structure still carries a type, a legacy version, a 2-byte epoch, and a 48-bit sequence number. The ciphertext structure has a unified header whose first three bits are `001`. Those bits let a receiver distinguish a DTLS 1.3 ciphertext from older record types and from DTLS 1.2 records with a Connection ID.

The unified header bits are:

- C (0x10): a Connection ID is present. This comes from RFC 9146 and helps demultiplex associations when the usual IP address and port tuple changes, for example during a NAT rebinding or a mobile network handover.
- S (0x08): the sequence number is 16 bits if set, 8 bits if clear.
- L (0x04): the length field is present. If clear, the record occupies the rest of the datagram, which is allowed only for the final record in a datagram.
- E (two low bits): the low two bits of the epoch.

The full 64-bit sequence number and 64-bit epoch are reconstructed from the partial values on the wire. The receiver chooses the numerically closest value to one plus the highest successfully deprotected record in that epoch. Retransmissions must use the same epoch and keying material as the original transmission.

### 5.3 Record Number Encryption

DTLS 1.3 encrypts the record sequence number as well as the payload. This prevents an observer from tracking record counts directly. The mask is generated from part of the ciphertext using the underlying AEAD algorithm: AES-ECB for AES-based suites, or the ChaCha20 block function for ChaCha20-based suites. The mask is XORed with the on-the-wire sequence number bytes. A separate `sn_key` is derived per epoch with HKDF-Expand-Label.

Because the mask needs at least 16 bytes of ciphertext, short plaintexts must be padded. Most DTLS AEAD suites have a 16-byte authentication tag and need no extra padding; `TLS_AES_128_CCM_8_SHA256` has a shorter tag and can require it.

### 5.4 One Record, One Datagram

A DTLS record must fit inside a single datagram. Multiple records may be packed into one datagram, but a record may not span two datagrams. This matters because IP fragmentation is fragile: if one fragment is lost, the whole datagram is lost, and firewalls often drop fragments.

RFC 9147 says the DTLS record layer should make Path MTU estimates available to upper layers. If retransmissions fail and the PMTU is unknown, the handshake should back off to smaller records; the RFC suggests 2 to 3 attempts before backing off.

### 5.5 Anti-Replay Protection

Each record has a sequence number within its epoch. DTLS can reject duplicates using a sliding receive window, the same technique used in IPsec ESP.

- The right edge of the window is the highest validated sequence number in the epoch.
- Records older than the left edge are rejected.
- Records inside the window are checked against a bitmap of already received numbers.
- The window is updated only after a record is successfully deprotected, so an attacker cannot advance it with forged packets.
- A separate window is maintained for each epoch.

The feature is optional because packet duplication can be caused by routing errors rather than attacks. RFC 6347 required a minimum window of 32 and preferred 64. RFC 9147 leaves the size to the implementation but recommends choosing one large enough for the data rate.

### 5.6 Invalid Records

This is a major behavioral difference from TLS. TLS tears down a connection when a record fails its integrity check. DTLS silently discards the bad record and preserves the association, because records are independent.

RFC 9147 warns that over UDP, generating fatal alerts in response to invalid records is a bad idea. UDP source addresses are easy to forge, so an attacker could make your server send alerts to unrelated victims, turning it into an amplifier. Implementations that do send alerts should use fatal level and should preferably do so only over transports resistant to forgery, such as SCTP with authentication.

---

## 6. The DTLS Handshake

### 6.1 Changes from the TLS Handshake

DTLS 1.3 reuses the TLS 1.3 handshake messages and flows, with four changes.

1. Handshake messages gain a sequence number plus fragment offset and length.
2. A retransmission timer handles lost messages, and messages are grouped into flights.
3. A new ACK content type acknowledges received handshake messages.
4. The cookie extension provides return-routability, because UDP has no TCP three-way handshake to prove the source address is real.

DTLS does not use TLS compatibility mode. DTLS servers must not echo the client's legacy session ID, and endpoints must not send ChangeCipherSpec messages in DTLS 1.3.

### 6.2 The Cookie Exchange

Without a cookie exchange, an attacker can send many ClientHello messages with a forged source address. The server would allocate state and send a large Certificate message to the victim, amplifying the attack.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello, no cookie
    S->>C: HelloRetryRequest + cookie extension
    Note over S: Server creates no per-client state yet
    C->>S: ClientHello + cookie extension
    S->>C: ServerHello and rest of handshake
```

The server computes the cookie as a keyed hash over the client's address and the parameters of the first ClientHello, using a secret that changes periodically. It does not store per-client state. When the second ClientHello arrives, the server verifies the cookie. Only a client that actually received the cookie and can send back its exact contents can pass.

- In DTLS 1.2, the cookie is carried in a separate HelloVerifyRequest message and a cookie field inside ClientHello.
- In DTLS 1.3, the cookie is carried in the cookie extension of a HelloRetryRequest and of the second ClientHello. This reuses a TLS 1.3 mechanism instead of inventing a DTLS-only message.

> [!warning]+ Cookies are not a complete DoS defense
>
> RFC 9147 states plainly that the cookie exchange does not defend against attacks from valid IP addresses. It stops spoofed-source amplification, not a botnet. Servers should rotate the cookie secret frequently and may accept two adjacent secrets briefly so that legitimate clients are not dropped during rotation.

### 6.3 Handshake Message Format

DTLS extends the TLS handshake header.

| Field | Size | Purpose |
|---|---|---|
| Message type | 1 byte | Identifies the handshake message |
| Length | 3 bytes | Total length of the original message, not this fragment |
| Message sequence number | 2 bytes | Orders handshake messages; retransmissions reuse the same value |
| Fragment offset | 3 bytes | Byte position of this fragment within the original message |
| Fragment length | 3 bytes | Length of this fragment |
| Body | variable | The message contents |

If a certificate chain is 8 KiB and the usable datagram size is 1200 bytes, the sender splits it into several handshake messages that all carry the same message sequence number, with offsets 0, 1200, 2400, and so on. The receiver buffers fragments until it has the whole message. Implementations must handle overlapping fragment ranges, which allows a sender to retry with smaller fragments if the PMTU changes.

### 6.4 Flights and Retransmission

A flight is a group of handshake messages that are treated as one unit for timing and retransmission. If any message in the flight is missing, the receiver does not advance, and the sender retransmits the whole flight after its timer expires.

The DTLS 1.2 full handshake uses six flights:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Flight 1: ClientHello
    S->>C: Flight 2: HelloVerifyRequest
    C->>S: Flight 3: ClientHello with cookie
    S->>C: Flight 4: ServerHello, Certificate, ServerKeyExchange, ServerHelloDone
    C->>S: Flight 5: ClientKeyExchange, CertificateVerify, ChangeCipherSpec, Finished
    S->>C: Flight 6: ChangeCipherSpec, Finished
```

DTLS 1.3 follows the TLS 1.3 flow instead, with HelloRetryRequest carrying the cookie and no ChangeCipherSpec. Each side maintains a retransmission timer. The server does not retransmit HelloRetryRequest, which keeps it stateless.

The 1.3 ACK message, from RFC 9147 Section 7, lets a receiver tell the sender which handshake records it has seen. This allows a sender to retransmit only what is missing instead of the whole flight, which is valuable when only a small fragment was lost.

---

## 7. Key Updates, Epochs, and Connection IDs

When keys change, the epoch increments in DTLS 1.2. In DTLS 1.3, KeyUpdate messages rotate traffic keys similarly to TLS 1.3, and the connection epoch is an internal 8-byte counter whose low two bytes appear in the header.

An implementation must abandon or rekey an association before the sequence number wraps, and it must never let the epoch wrap. If the epoch would wrap, a new association must be created.

The Connection ID extension from RFC 9146 gives each association an identifier carried in records. This solves a real problem for mobile clients: when a NAT mapping changes, the source IP and port change, and without a CID the server cannot match incoming datagrams to the right association. With a CID, the association survives the address change.

---

## 8. Cipher Suites and Usage Limits

DTLS 1.3 uses the TLS 1.3 cipher suites. RFC 9325 applies to both protocols and recommends AES-GCM and ChaCha20-Poly1305.

DTLS has stricter operational limits than TLS because it does not close a connection after a single failed record.

- Confidentiality limit (CL): the number of records protected with one key. For AES-GCM, RFC 9325 recommends the same 2^24.5 record limit used in TLS 1.3.
- Integrity limit (IL): the number of records allowed to fail authentication with one key. RFC 9147 sets 2^36 for AES-GCM and ChaCha20-Poly1305, and 2^23.5 for AES-128-CCM.
- `TLS_AES_128_CCM_8_SHA256` must not be used in DTLS without extra anti-forgery safeguards, because its short tag does not provide a safe integrity limit.

For AES-128-CCM, RFC 9147 Appendix B derives a confidentiality limit of 2^23 packets. These limits explain why long-lived DTLS sessions need key updates even when little data is being sent.

---

## 9. Security Considerations

- Amplification. A forged ClientHello can cause a server to send a large response to a victim. The cookie exchange and careful record sizing are the defenses.
- State exhaustion. Without cookies, an attacker can force the server to allocate handshake state for many fake clients.
- Replay. The sliding window provides optional protection. Applications must enable it when duplicate packets could cause harm.
- Forgery probes. Because DTLS discards invalid records rather than terminating, an implementation can become an error oracle. Use constant-time checks and do not reveal detailed failure information.
- Fragmentation abuse. Overlapping fragments and very small fragments can consume memory. implementations must bound buffering.
- Downgrade. Negotiate only DTLS 1.2 and 1.3, and prefer 1.3 as RFC 9325 requires.
- Certificate validation. DTLS uses the same X.509 validation rules as TLS. Skipping hostname validation, a temptation in some embedded and WebRTC code, destroys the authentication guarantee.
- Eavesdropping on metadata. DTLS does not hide IP addresses or packet sizes. See [[TLS]] Section 16.2 for the general point about traffic analysis.

---

## 10. Practical Inspection and Troubleshooting

### 10.1 Wireshark

| Display filter | What it shows |
|---|---|
| `dtls` | All DTLS records |
| `dtls.handshake.type == 1` | ClientHello messages |
| `dtls.record.epoch` | Epoch values, useful for finding rekeys |
| `dtls.record.sequence_number` | Record sequence numbers |
| `udp.port == 4433` | Common DTLS test port, if used |

As with TLS, decrypted content requires session secrets. For DTLS 1.2, some clients can export the master secret. For DTLS 1.3, key logging support varies by implementation and is less universal than `SSLKEYLOGFILE` in browsers. Do not assume you can decrypt a DTLS capture.

### 10.2 Command-Line Tests

```bash
openssl s_client -dtls1_2 -connect 192.168.1.10:4433
```

- `-dtls1_2` forces DTLS 1.2 rather than TCP-based TLS.
- `-connect` gives the target address and UDP port.
- The rest of the output is interpreted like the TLS version: negotiated version, cipher suite, certificate chain, and verification result.

```bash
gnutls-cli --udp -p 4433 192.168.1.10
```

GnuTLS often has better DTLS 1.3 support than OpenSSL command-line tools. The `--udp` flag selects datagram mode and `-p` sets the port.

> [!warning]+ Lab context
>
> Run these only against devices you own or are authorized to test. A DTLS server under your control can be started with `openssl s_server -dtls1_2 -accept 4433 -cert server.crt -key server.key` for learning purposes.

### 10.3 Common Failure Modes

| Symptom | Likely cause | Check |
|---|---|---|
| Handshake repeats forever | A flight or fragment is lost and the MTU is too large | Reduce record size; check PMTU and firewall fragment handling |
| Server sends HelloRetryRequest repeatedly | Cookie rejected, often because the secret rotated or parameters changed | Verify the client repeats the same parameters and that secrets overlap during rotation |
| `unknown_ca` or certificate error | Missing intermediate, expired certificate, or hostname mismatch | Inspect the chain the server actually sends |
| Records silently disappear | Anti-replay window too small or sequence reconstruction problem | Increase replay window; check for heavy reordering |
| NAT causes traffic to stop | Association bound to the old IP and port | Enable Connection IDs |
| Intermittent failures only on long sessions | AEAD key usage limit reached | Enable KeyUpdate before the limit |
| Works on TCP-based TLS but not DTLS | Application assumed in-order delivery | Fix the application; DTLS deliberately preserves loss and reordering |

---

## 11. TLS and DTLS Compared

| Property | TLS | DTLS |
|---|---|---|
| Underlying transport | Reliable, ordered stream, normally TCP | Unreliable datagrams, normally UDP |
| Current version | 1.3, RFC 8446 | 1.3, RFC 9147 |
| Previous supported version | 1.2, RFC 5246 | 1.2, RFC 6347 |
| Record sequence number | Implicit | Explicit in every record |
| Epoch | Not exposed in the record header | Carried in the record header |
| Record independence | Records depend on prior state | Records can be decrypted independently |
| Handshake message ordering | Strict order required | message_seq allows reordering and queueing |
| Handshake fragmentation | Not needed | Required to avoid IP fragmentation |
| Lost handshake messages | Handled by TCP retransmission | Flights, timers, retransmission, and ACKs |
| Source address validation | TCP handshake provides it | Stateless cookie exchange |
| Bad record | Fatal error terminates connection | Silently discarded, association continues |
| Replay protection | Freshness comes from connection randomness | Optional sliding window per epoch |
| 0-RTT | Supported in 1.3 | Not part of DTLS 1.3 |
| Connection ID | Not applicable | Available via RFC 9146 |
| Typical use | Web, mail, DNS over TLS | WebRTC, SIP, CoAP, gaming, VPN data channels |

---

## 12. Quick Review Questions

1. Why does TLS fail over UDP? Give two concrete reasons.
2. Which fields did DTLS add to the TLS handshake header, and what problem does each solve?
3. What is an epoch, and why is it needed alongside a sequence number?
4. How does the cookie exchange prevent amplification without storing per-client state?
5. Why does DTLS discard invalid records instead of terminating the association?
6. Name two real uses of DTLS and one protocol that looks similar but does not use it.
7. What is the difference between DTLS 1.2 and DTLS 1.3 cookie exchange messages?

Answers are in Section 11's comparison table and in Sections 1, 5, 6, 9, and 3 respectively.

---

## References

- [RFC 9147: The Datagram Transport Layer Security (DTLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9147)
- [RFC 6347: Datagram Transport Layer Security Version 1.2](https://www.rfc-editor.org/rfc/rfc6347)
- [RFC 4347: Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc4347)
- [RFC 9325: Recommendations for Secure Use of TLS and DTLS (BCP 195)](https://www.rfc-editor.org/rfc/rfc9325)
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [RFC 9146: Connection Identifier for DTLS 1.2](https://www.rfc-editor.org/rfc/rfc9146)
- [RFC 5764: Datagram Transport Layer Security (DTLS) Extension to Establish Keys for SRTP](https://www.rfc-editor.org/rfc/rfc5764)
- [RFC 5763: Framework for Establishing an SRTP Security Context Using DTLS](https://www.rfc-editor.org/rfc/rfc5763)
- [RFC 7925: TLS/DTLS Profiles for the Internet of Things](https://www.rfc-editor.org/rfc/rfc7925)
- [RFC 9001: Using TLS to Secure QUIC](https://www.rfc-editor.org/rfc/rfc9001)
- [RFC 7983: Multiplexing Scheme Updates for Secure Real-time Transport Protocol](https://www.rfc-editor.org/rfc/rfc7983)
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/)
