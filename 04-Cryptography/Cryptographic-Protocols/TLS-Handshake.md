---
title: TLS Handshake
aliases:
  - TLS 1.3 Handshake
  - Handshake Protocol
tags:
  - cryptography
  - protocols
  - tls
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# TLS Handshake

> [!info]+ Key idea
>
> The TLS 1.3 handshake is a state machine that moves from unauthenticated cleartext messages to encrypted, transcript-bound authentication in two round trips. Its three phases are key exchange, server parameters, and authentication, and every transition is constrained by keys and checks established earlier.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Scope

The general TLS protocol is described in [[TLS]]. This note treats the handshake itself as a protocol object: its flights, its state machine, its transcript rules, and its error handling. The cryptographic derivations are in [[TLS-1.3]] and [[HKDF-in-TLS]], and individual messages have their own notes.

---

## 2. Handshake Types and Framing

TLS 1.3 defines these handshake message types, each identified by a one-byte code:

| Code | Message | Purpose |
|---|---|---|
| 1 | client_hello | Offer parameters and key shares |
| 2 | server_hello | Select parameters and provide share |
| 3 | hello_retry_request | Ask for a different key share |
| 4 | new_session_ticket | Issue a resumption PSK |
| 5 | end_of_early_data | Mark end of 0-RTT data |
| 8 | encrypted_extensions | Protected extension responses |
| 11 | certificate | Certificate chain |
| 13 | certificate_request | Request client certificate |
| 15 | certificate_verify | Signature over transcript |
| 20 | finished | MAC over transcript |
| 24 | key_update | Rotate application traffic keys |
| 254 | message_hash | Synthetic transcript entry after HelloRetryRequest |

Every handshake message begins with a one-byte type and a three-byte length giving the number of bytes that follow. A single record may carry several handshake messages, and a single handshake message may span several records. Receivers must reassemble before parsing. The rules are specified in RFC 8446 section 4 and summarized in [[Protocol-Messages]].

---

## 3. Flights

A flight is a group of messages sent before the sender expects a response. TLS 1.3 has four main flights.

Flight 1, client to server: ClientHello, optionally followed by early application data in 0-RTT mode.

Flight 2, server to client: ServerHello or HelloRetryRequest, then EncryptedExtensions, optional CertificateRequest, Certificate, CertificateVerify, and Finished, optionally followed by application data.

Flight 3, client to server: optional Certificate and CertificateVerify, then Finished.

Flight 4: post-handshake NewSessionTicket and KeyUpdate messages as needed.

The phrase "one round trip time" means that the client can send application data after receiving flight 2 and sending flight 3, having seen one response from the server. With 0-RTT, the client sends data in flight 1 and achieves apparent zero additional round trips.

---

## 4. The Client State Machine

The client's path through the handshake is shown below in a simplified form. The full version is in RFC 8446 Appendix A.

```mermaid
stateDiagram-v2
    [*] --> START
    START --> WAIT_SH: "send ClientHello"
    WAIT_SH --> WAIT_HRR: "receive HelloRetryRequest"
    WAIT_HRR --> WAIT_SH: "send second ClientHello"
    WAIT_SH --> WAIT_EE: "receive ServerHello and install handshake keys"
    WAIT_EE --> WAIT_CERT: "receive EncryptedExtensions"
    WAIT_CERT --> WAIT_CV: "receive Certificate and validate chain"
    WAIT_CV --> WAIT_FIN: "receive CertificateVerify and verify signature"
    WAIT_FIN --> SEND_FIN: "verify server Finished"
    SEND_FIN --> CONNECTED: "send Finished and install application keys"
    CONNECTED --> CONNECTED: "KeyUpdate and application data"
    SEND_FIN --> CLOSED: "verification failure"
    WAIT_CERT --> CLOSED: "bad certificate"
```

The state carries the available keys. Before WAIT_SH the client has no traffic keys. After receiving ServerHello it can decrypt all subsequent server messages. After sending Finished it has application traffic keys. An implementation that decrypts with the wrong generation fails immediately.

---

## 5. Transcript Rules

The transcript is the byte-for-byte concatenation of handshake messages. Record headers are excluded, but message type and length fields are included. Several points require care.

- After ServerHello, each side computes the transcript hash and feeds it into Derive-Secret. This hash covers ClientHello and ServerHello only.
- CertificateVerify signs a hash covering all messages through Certificate, not including CertificateVerify itself.
- Server Finished uses a hash through CertificateVerify.
- Client Finished uses a hash through the server Finished and any client Certificate and CertificateVerify.
- Application traffic secrets use a transcript through the server Finished.
- The resumption master secret uses a transcript through the client Finished.

HelloRetryRequest changes the rules. The first ClientHello is replaced in the transcript by a synthetic message_hash message whose body is the hash of the original ClientHello bytes. The subsequent sequence is message_hash, HelloRetryRequest, second ClientHello, ServerHello, and so on. This preserves the cryptographic contribution of the first flight without requiring both full ClientHellos to be stored.

> [!important]+ Transcript errors are fatal
>
> If the receiver's transcript differs by one byte from the sender's, the Finished MAC will not verify. There is no recovery path. Implementations must build the transcript incrementally as messages arrive and must include compatibility messages in the right places.

---

## 6. Middlebox Compatibility Artifacts

Many networks contain devices that expect TLS 1.2 message patterns. TLS 1.3 can send two compatibility artifacts.

- The ClientHello may contain a 32-byte legacy_session_id. A TLS 1.3 server that supports compatibility echoes a random 32-byte value in ServerHello; otherwise it echoes the client's value or an empty value.
- After ServerHello, the client and server may each send a ChangeCipherSpec record with value `01`. This record has no cryptographic meaning.

A state machine must treat these as transport artifacts, not as TLS 1.2 key-change events. Implementations that interpret ChangeCipherSpec literally will install keys too early or skip message decryption. See [[Protocol-Versioning]] and [[Protocol-State-Machines]].

---

## 7. Error Handling

A failure at any step aborts the handshake with a fatal alert. Common alerts and their causes are:

| Alert | Typical cause |
|---|---|
| unexpected_message | Message received in wrong state |
| illegal_parameter | Invalid field, including downgrade sentinel |
| bad_record_mac | AEAD verification failed |
| decrypt_error | Signature or MAC could not be verified |
| bad_certificate | Certificate malformed or invalid |
| certificate_unknown | No acceptable trust path |
| unsupported_certificate | Certificate type not supported |
| handshake_failure | No common algorithms or groups |
| protocol_version | Peer version unacceptable |
| no_application_protocol | ALPN selection missing |

TLS 1.3 forbids sending multiple alerts for one failure and requires a clean transition to CLOSED. An implementation must not continue processing messages after a fatal alert.

For errors involving decryption or verification, the alert content must not distinguish which internal check failed. This uniform handling prevents padding-oracle-style leakage. AEAD removes most of the original side channel, but error string differences can still leak in poorly written code.

---

## 8. Post-Handshake Messages

The handshake does not end completely at connection setup. TLS 1.3 defines several post-handshake messages.

- NewSessionTicket carries information from which the client derives a PSK for resumption.
- KeyUpdate rotates application traffic keys. The sender derives the next generation with label "traffic upd" and may request the peer to update as well.
- CertificateRequest can be sent post-handshake if post_handshake_auth was negotiated. The client replies with Certificate, CertificateVerify, and Finished. RFC 9325 warns that post-handshake authentication has problems in multiplexed protocols such as HTTP/2, mirroring earlier renegotiation issues.

These messages are encrypted with application traffic keys and are not part of the handshake transcript used for Finished. They do have their own ordering rules.

---

## 9. Inspection Example

```bash
openssl s_client -connect localhost:8443 -tls1_3 -msg -state 2>&1 | Select-String -Pattern "ClientHello|ServerHello|EncryptedExtensions|Certificate|Finished"
```

Objective: display the handshake message sequence from a local TLS 1.3 server. Dependencies: OpenSSL 3.x and PowerShell or a POSIX shell with grep. The server must use a locally generated lab certificate. Expected output: readable ClientHello and ServerHello lines, followed by encrypted handshake messages. Exact formatting differs between OpenSSL versions. Not executed here.

For a more complete view, use Wireshark with a key log file. Configure the client to write TLS secrets to a file, then load that file into Wireshark's TLS protocol preferences. Only do this on endpoints and networks you control.

---

## 10. Common Implementation Errors

- Rebuilding the transcript from stored message bodies without type and length headers, producing a wrong hash.
- Resetting the transcript after HelloRetryRequest instead of using message_hash.
- Installing application keys before verifying the peer's Finished.
- Treating ChangeCipherSpec as a real key change.
- Sending alert details that differ by internal failure path.
- Allowing post-handshake CertificateRequest when post_handshake_auth was not negotiated.
- Failure to reject duplicate handshake message types within a flight.

Each of these is a logic bug that can invalidate the protocol's security even when all primitives are correct. [[Formal-Protocol-Analysis]] explains how some can be found by model checking.

---

## 11. Summary

The TLS 1.3 handshake is a four-flight exchange governed by a strict state machine. Its transcript binds every capability and key share to the final authentication messages, and each state determines which keys may be used. Compatibility records are deliberately inert, errors must be uniform and fatal, and post-handshake messages extend the connection without reopening negotiation.

---

## 11. Frequently Asked Questions

Why are there four flights instead of two? The client must send an offer, the server must respond with negotiated parameters and its authentication messages, the client must send its own authentication, and post-handshake messages may follow. Each flight depends on keys established in the previous one.

What happens if the server cannot accept any key share? It sends HelloRetryRequest naming an acceptable group. The client generates a fresh share and sends a second ClientHello. The transcript is not restarted.

Is the transcript reset after HelloRetryRequest? No. A synthetic message_hash message replaces the first ClientHello in the transcript, so the first flight still contributes to the hash.

Why is ChangeCipherSpec present in a TLS 1.3 capture? It is a compatibility artifact for middleboxes that expect TLS 1.2 framing. It has no cryptographic effect.

Can the server send application data before the client's Finished? Yes, after its own Finished. If client authentication is in use, that data goes to a peer whose identity has not yet been confirmed.

Which message proves key confirmation? Finished, in both directions. CertificateVerify proves possession of the private key; Finished proves that the derived secrets and transcript match.

What does an unexpected message produce? An unexpected_message fatal alert and connection closure.

---

## 12. Review Questions

1. List the three phases of the TLS 1.3 handshake. Key exchange, server parameters, authentication.

2. Which messages are encrypted with handshake traffic keys? Everything from EncryptedExtensions onward.

3. What is the HelloRetryRequest random value? SHA-256 of the ASCII string "HelloRetryRequest" followed by 24 zero bytes.

4. Name three post-handshake messages. NewSessionTicket, KeyUpdate, and post-handshake CertificateRequest.

5. Why does message order matter? Each message is interpreted using keys and state created by earlier messages.

---

## 13. Security Analysis

The handshake state machine is a security boundary. An implementation that accepts a message in the wrong state may decrypt with the wrong key, verify a signature with an unvalidated certificate, or skip a check entirely. The invariants in this note exist to prevent that.

Transcript correctness is the most common implementation failure. Every message must be hashed with its type and length header, and compatibility messages must be included in the specified positions. A one-byte difference causes a Finished mismatch that is difficult to diagnose without key logging.

Errors must be uniform and fatal. Distinguishing padding failures from MAC failures reopens oracle attacks; continuing after a validation failure gives the attacker a foothold. [[Protocol-State-Machines]] develops the general state-machine principles behind these rules.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 8447: IANA Registry Updates for TLS and DTLS](https://www.rfc-editor.org/rfc/rfc8447) — IETF, 2018. Accessed 2026-11-24.
- [NIST SP 800-52 Rev. 2: Guidelines for the Selection, Configuration, and Use of Transport Layer Security Implementations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-52r2.pdf) — NIST, 2019. Accessed 2026-11-24.
