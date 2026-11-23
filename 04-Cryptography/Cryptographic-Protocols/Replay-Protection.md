---
title: Replay Protection
aliases:
  - Anti-Replay
  - Freshness Protection
tags:
  - cryptography
  - protocols
  - attacks
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Replay Protection

> [!info]+ Key idea
>
> Replay protection makes sure a message or connection accepted now was created now. TLS 1.3 achieves it for ordinary data through fresh server randomness and implicit sequence numbers, but 0-RTT early data is an explicit exception that needs application-level defenses.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. What Replay Means

A replay attack occurs when an attacker records a valid message or handshake and sends it again later, hoping it will be accepted as fresh. The attacker does not need to break any cryptography. It only needs the receiver to lack a way to tell old from new.

Replays come in several forms.

- Whole-connection replay: the attacker repeats a complete recorded handshake and data stream.
- Message replay: the attacker repeats one message inside an existing connection, for example a transfer instruction.
- Cross-context replay: the attacker takes a valid message from one protocol or session and uses it in another.
- Early-data replay: the attacker repeats 0-RTT data from a resumption attempt.

The defenses differ. Whole-connection replay is defeated by fresh keys and fresh randoms; message replay is defeated by sequence numbers; cross-context replay is defeated by domain separators and transcript binding.

---

## 2. Mechanisms

### 2.1 Nonces and Challenges

If a receiver sends a new random challenge in every exchange and requires the peer's proof to cover it, a recorded answer from an earlier exchange will not match. This is the challenge-response pattern in [[Authentication-Protocols]] and [[Nonces-and-Challenges]].

### 2.2 Sequence Numbers

In a stream protected by AEAD, each record carries an implicit sequence number that is mixed into the nonce. A receiver tracks the expected sequence number and rejects a record whose number is wrong or duplicated. Because the number is implicit, the attacker cannot change it without breaking authentication.

TLS 1.3 uses a 64-bit sequence number XORed with the write IV to form the per-record nonce. The number resets whenever a new traffic key is installed, so record replay across key generations is impossible even if a number repeats.

### 2.3 Timestamps

A receiver can accept a message only if its timestamp lies within a window. This requires synchronized, trustworthy clocks and still permits replay inside the window. Timestamps are common in Kerberos and in some token formats, but TLS 1.3 avoids depending on them for ordinary handshakes.

### 2.4 One-Time Values and Ticket Age

Single-use tickets and recorded ClientHello values are operational anti-replay measures used with 0-RTT. RFC 8446 also describes freshness checks based on comparing the client's claimed ticket age with the server's observation, allowing a small tolerance.

---

## 3. Replay Protection in TLS 1.3 Handshakes

A full TLS 1.3 handshake has strong replay protection.

1. The server contributes a fresh 32-byte ServerHello.random in every handshake.
2. The server contributes a fresh ephemeral key share in certificate-based handshakes.
3. Both randoms and both key shares enter the transcript hash.
4. The traffic secrets are derived from that transcript hash and the (EC)DHE secret.
5. The Finished MAC proves that both sides derived the same keys over the same transcript.

If an attacker replays an old ClientHello, the server's new random and new ephemeral share produce different keys. The old Finished message no longer verifies. If an attacker replays an old ServerHello, the client's fresh random produces different keys and the client rejects the Finished.

Even in PSK-only mode, where there is no ephemeral DHE, the fresh randoms make each handshake's keys different. The attacker can replay the client's binder, but the server's Finished is bound to a new transcript the attacker cannot forge.

---

## 4. Replay Protection for Application Records

After the handshake, each direction uses a separate traffic secret and an AEAD key derived from it. The nonce for record $i$ is $\text{write\_iv} \oplus i$. The receiver expects record numbers in order.

An attacker who records record $i$ and reinjects it later fails for two reasons. The sequence number would be wrong, so the nonce would be wrong and the AEAD tag would not verify; and even if the attacker somehow adjusted the number, the recorded tag was computed over the original record contents and nonce.

The record layer also binds the TLS record header to the authentication tag as additional data. Changing the content type or protocol version in the header invalidates the tag. See [[AEAD-in-TLS]].

---

## 5. The 0-RTT Exception

0-RTT early data is the recognized weak spot. The client encrypts early data with a client_early_traffic_secret derived from the offered PSK and the ClientHello:

$$
\text{client\_early\_traffic\_secret} =
\text{Derive-Secret}(\text{Early Secret}, \text{''c e traffic''}, \text{ClientHello})
$$

The server's random is not yet known, so the secret is identical if the client repeats the same ClientHello and PSK. An attacker who records the first flight can replay it.

```mermaid
sequenceDiagram
    participant A as "Attacker"
    participant S as "Server"
    A->>S: "Recorded ClientHello with early_data"
    A->>S: "Recorded early application data"
    S->>A: "ServerHello and Finished"
    A->>S: "Recorded or missing client Finished"
    Note over S: "Early data may already have been processed"
```

The diagram shows why the problem is serious: the server may act on the early data before it discovers that the handshake cannot complete. The defenses are therefore mostly operational.

- Single-use tickets: the server removes a ticket as soon as it is used. This works well when all servers share a ticket database, and badly in large distributed deployments.
- ClientHello recording: the server stores a hash of recent ClientHellos and rejects duplicates within a window.
- Freshness checks: the server compares the client's ticket age with its own observation of when the ticket was issued.
- Application rules: allow 0-RTT only for idempotent requests. RFC 9325 says applications must avoid 0-RTT unless a specification for that application clarifies when it is safe. For HTTP, RFC 8470 provides guidance.

The security properties of 0-RTT are explicitly weaker: the data is not forward secret and there is no guarantee of non-replay between connections. TLS does guarantee that data cannot be duplicated within one connection and that 0-RTT data cannot be mistaken for 1-RTT data, because different keys are used.

---

## 6. Replay in Other Protocols

The same patterns appear elsewhere.

- Kerberos uses timestamps and authenticator nonces; see [[Kerberos]].
- IPsec uses an anti-replay window based on sequence numbers; see [[IPsec]].
- Secure messaging uses ratchets so that old message keys are discarded; see [[Double-Ratchet-Algorithm]].
- Challenge-response systems use server-generated nonces; see [[Authentication-Protocols]].

In every case the mechanism is one of four ideas: fresh randomness, counters, timestamps, or one-time state. The choice depends on whether the transport is reliable, whether clocks are synchronized, and whether the receiver can keep state.

---

## 7. Testing Replay Behavior Locally

A lab can demonstrate sequence-number rejection without attacking any real system. Start a local TLS 1.3 server, capture the first application-data record with Wireshark or TShark, and replay the same bytes into the same TCP connection. The connection will fail authentication and be torn down. This is an authorized local exercise.

For 0-RTT, use OpenSSL's `-early_data` option with a local server and repeat the first flight. The server log will show whether early data was accepted on the second attempt, depending on ticket configuration. Exact command syntax varies between OpenSSL versions, so verify with `openssl s_client -help` on the installed build. Illustrative procedure, not executed here.

> [!warning]+ Keep replays in the lab
>
> Replaying captured traffic against systems you do not own is unauthorized access or abuse, even if no data is changed. Use a local server and self-signed lab certificates only.

---

## 8. Summary

Replay protection is a property of the whole protocol, not of a single message. TLS 1.3 uses fresh randoms, ephemeral key shares, transcript-bound secrets, and implicit record sequence numbers to make ordinary replay infeasible. The exception is 0-RTT, whose keys do not depend on a fresh server contribution and which therefore requires single-use tickets, duplicate detection, freshness checks, and idempotent application semantics.

---

## 9. Frequently Asked Questions

Does a full TLS 1.3 handshake resist replay? Yes. Fresh server randomness and a fresh key share make old Finished messages invalid.

How do record sequence numbers prevent replay? Each record nonce depends on an implicit counter. A repeated record would use the wrong nonce and fail authentication.

Is 0-RTT protected at all? It cannot be duplicated within one connection and cannot be made to look like 1-RTT data, because different keys are used. Across connections, replay remains possible.

What are the three server-side 0-RTT defenses? Single-use tickets, ClientHello recording, and freshness checks based on ticket age.

Does TLS rely on clocks? Not for ordinary handshakes. Ticket-age checks are an approximation with tolerances, not a strict clock dependency.

Can an attacker replay a PSK binder? Yes, but the server's Finished and fresh randoms prevent the handshake from completing into usable new keys without the PSK-derived secrets matching the new transcript.

Is replay a protocol or application problem? For 0-RTT it is both. The protocol gives the tools; the application must avoid non-idempotent early requests.

---

## 10. Review Questions

1. Name four replay defenses. Nonces, sequence numbers, timestamps, and one-time state.

2. Why is early data not forward secret? It derives from the PSK and ClientHello only.

3. What does the server random contribute? Freshness that makes 1-RTT keys connection-specific.

4. Which RFC gives HTTP 0-RTT guidance? RFC 8470.

5. How does AEAD bind sequence numbers? Through the nonce derived from the implicit counter and write IV.

---

## 11. Security Analysis

Replay protection is a property of the whole protocol. A single fresh value in one message is not enough; every stage must be bound to the same execution. TLS 1.3 achieves this by feeding randoms, key shares, and the transcript into the key schedule so that a recorded handshake cannot reproduce the current keys.

The record layer extends the property to data. An attacker cannot duplicate a record within a connection because the implicit sequence number would be wrong. An attacker cannot move a record into another connection because the keys differ.

0-RTT is the deliberate exception. Its analysis is explicit in RFC 9846: the client should assume early data is not forward secret absent out-of-band knowledge of server behavior, and there is no non-replay guarantee between connections. Server-side mechanisms reduce risk but do not eliminate it. Applications must therefore treat early data as a performance optimization with security costs, not as ordinary TLS traffic.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 8470: Using Early Data in HTTP](https://www.rfc-editor.org/rfc/rfc8470) — IETF, 2018. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF, 2008. Accessed 2026-11-24.
- [NIST SP 800-52 Rev. 2: Guidelines for the Selection, Configuration, and Use of Transport Layer Security Implementations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-52r2.pdf) — NIST, 2019. Accessed 2026-11-24.
