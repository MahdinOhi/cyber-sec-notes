---
title: TLS Session Resumption
aliases:
  - Resumption
  - Session Tickets
tags:
  - cryptography
  - protocols
  - tls
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# TLS Session Resumption

> [!info]+ Key idea
>
> TLS 1.3 resumption reuses a secret from an earlier connection to authenticate a new one, skipping certificate exchange and saving a round trip. The server issues a NewSessionTicket, the client turns it into a PSK, and the next handshake uses that PSK with or without a fresh ephemeral exchange.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Why Resumption Exists

A full TLS 1.3 handshake requires two round trips and a certificate signature verification. For a client that reconnects frequently, repeating this is expensive. Resumption lets the peers reuse authenticated state from a previous connection, reducing latency and computation.

TLS 1.2 provided session identifiers and session tickets. TLS 1.3 replaced both with a single PSK-based mechanism defined in RFC 8446 section 4.6.1. [[TLS-1.2]] describes the older approaches; this note explains the new one.

---

## 2. NewSessionTicket

After the handshake completes, the server may send one or more NewSessionTicket messages.

```text
struct {
    uint32 ticket_lifetime;
    uint32 ticket_age_add;
    opaque ticket_nonce<0..255>;
    opaque ticket<1..2^16-1>;
    Extension extensions<0..2^16-2>;
} NewSessionTicket;
```

Fields of interest:

- ticket_lifetime is a hint in seconds, capped at about one week by RFC 8446. A value of zero means the ticket must not be used.
- ticket_age_add is a random 32-bit value used to obscure the ticket's age.
- ticket_nonce is a fresh value that makes each ticket produce a different PSK.
- ticket is an opaque value, usually encrypted and authenticated by the server.
- extensions may include early_data, allowing 0-RTT with this ticket.

The ticket itself is not a secret the client must protect with encryption, but it is a bearer credential. Anyone who obtains it can attempt resumption. Servers should bind tickets to a context such as the client address if their deployment allows it, though this breaks mobility.

---

## 3. Deriving the PSK

The server derives the resumption master secret from the completed handshake:

$$
\text{resumption\_master\_secret} =
\text{Derive-Secret}(\text{Master Secret}, \text{''res master''}, \text{transcript through client Finished})
$$

Each ticket yields a distinct PSK using the ticket_nonce:

$$
\text{PSK} =
\text{HKDF-Expand-Label}(\text{resumption\_master\_secret},
\text{''resumption''}, \text{ticket\_nonce}, \text{Hash.length})
$$

The client computes the same value. The KDF hash is the one selected by the cipher suite of the original connection, so the server must remember it when decrypting a ticket. See [[PSK]] and [[HKDF-in-TLS]].

---

## 4. The Resumption Handshake

```mermaid
sequenceDiagram
    participant C as "Client"
    participant S as "Server"
    Note over C,S: "Original handshake produced resumption_master_secret"
    S->>C: "NewSessionTicket with ticket and ticket_nonce"
    C->>S: "ClientHello with pre_shared_key binder and key_share"
    S->>C: "ServerHello with pre_shared_key and key_share"
    S->>C: "EncryptedExtensions"
    S->>C: "Finished"
    C->>S: "Finished"
    C->>S: "Application Data"
    S->>C: "Application Data"
```

There is no Certificate or CertificateVerify message. The server authenticates by demonstrating knowledge of the PSK through its Finished message. The client authenticates implicitly with the PSK binder and its Finished.

If the server includes a key_share, the mode is psk_dhe_ke and the new connection has forward secrecy even if the resumption master secret later leaks. If it does not, the mode is psk_ke and forward secrecy is lost for the resumed connection. RFC 9325 recommends selecting psk_dhe_ke and responding with a key_share.

A client offering a PSK should also send a key_share so the server can decline resumption and fall back to a full handshake without an extra round trip. See [[Key-Share]].

---

## 5. Stateful and Stateless Designs

A stateful server stores the ticket and its associated secrets in a database. This makes revocation easy: delete the ticket. It requires shared storage across a server fleet.

A stateless server encrypts the ticket contents with a locally held ticket-encryption key. No database is needed, but revocation is difficult and a stolen key compromises all tickets encrypted with it. RFC 9325 recommends:

- using a ticket-encryption key at least as strong as the TLS cipher suite;
- rotating ticket keys regularly, for example weekly;
- destroying old keys at the end of their validity period;
- limiting ticket lifetime to less than the key rotation period;
- for TLS 1.2, avoiding resumption of sessions older than two rotation periods.

These limits preserve the forward secrecy benefit of the original handshake. A long-lived ticket key effectively creates a long-lived secret whose compromise reveals many sessions.

---

## 6. 0-RTT and Resumption

The early_data extension in a NewSessionTicket tells the client that the ticket may be used for 0-RTT. The client then sends early application data in its first flight, protected with client_early_traffic_secret.

The security trade-off is significant. Early data is not forward secret and is replayable across connections because its keys do not depend on a fresh server contribution. RFC 8446 section 8 describes three server defenses: single-use tickets, ClientHello recording, and freshness checks based on ticket age. RFC 9325 says applications must avoid 0-RTT unless their specification defines when it is safe.

For HTTP, RFC 8470 provides guidance and recommends limiting early data to idempotent requests. [[Replay-Protection]] explains the underlying problem.

---

## 7. Privacy Considerations

Session tickets are long-lived identifiers. A server that issues traceable tickets can follow a client across connections and IP addresses. RFC 8446 and RFC 9325 note this privacy concern. Mitigations include encrypting ticket contents, rotating keys frequently, and limiting ticket lifetime.

The pre_shared_key extension is sent in cleartext in ClientHello, so an observer can see that a client is resuming and can correlate the PSK identity if it is not encrypted inside the ticket. Implementations should avoid stable, guessable identity values.

---

## 8. Verification in a Lab

```bash
openssl s_client -connect localhost:8443 -tls1_3 -sess_out session.pem
openssl s_client -connect localhost:8443 -tls1_3 -sess_in session.pem
```

Objective: save and then reuse TLS session state to observe resumption. Dependencies: OpenSSL 3.x and a local server with lab certificates. Expected output: the second connection reports "Reused session ID" or similar. Output format varies by version. Not executed here.

Use Wireshark to confirm that the resumed handshake omits Certificate and CertificateVerify. This requires key logging only if you want to inspect encrypted fields; the message count itself is visible from record sizes and handshake labels.

---

## 9. Summary

TLS 1.3 resumption derives a PSK from the resumption master secret and a ticket nonce, then uses it in a shortened handshake that omits certificates. PSK with ephemeral DHE preserves forward secrecy, while PSK alone does not. Ticket lifetime and key rotation are security parameters, not merely performance settings, and 0-RTT adds replay and privacy risks that require application-level care.

---

## 10. Worked Example: Two Resumptions With Different Modes

A client completes a full TLS 1.3 handshake and receives two NewSessionTicket messages. Ticket A has a 7-day lifetime and no early_data extension. Ticket B has a 1-hour lifetime and allows early data. Each has a different ticket_nonce, so the two PSKs differ even though the resumption master secret is the same.

For the first resumption, the client offers Ticket A with a key_share and psk_key_exchange_modes set to psk_dhe_ke. The server accepts, responds with pre_shared_key and its own key_share, and the handshake has forward secrecy. No certificate is sent.

For the second resumption, the client offers Ticket B plus early_data and sends a GET request in the first flight. The server accepts early data, so the request is processed before the handshake finishes. Because GET is idempotent, replay is less dangerous. If the client had sent a payment request, an attacker replaying the first flight could cause a second payment. This is why RFC 9325 requires application-level guidance for 0-RTT.

If the server declines the PSK in either case and performs a full handshake, the client must be able to continue. This is why offering a key_share alongside a PSK is recommended.

---

## 11. Frequently Asked Questions

What is the difference between a session ID and a ticket? TLS 1.2 session IDs refer to server-side state; tickets are opaque blobs the client stores. TLS 1.3 uses PSKs derived from tickets, not session IDs.

Does resumption skip server authentication? It skips the certificate exchange. Authentication comes from the PSK and the server's Finished message.

Is resumption forward secret? Only if psk_dhe_ke is used. PSK-only resumption loses the property.

How long should tickets live? RFC 9325 recommends limiting validity and rotating ticket-encryption keys regularly, for example weekly.

Can tickets be used across servers? Only if the servers share ticket keys or a ticket database. Otherwise resumption fails and a full handshake occurs.

Do tickets leak privacy? They are long-lived identifiers. Traceable tickets can let a server follow a client across connections and addresses.

What if a client does not support resumption? RFC 9846 requires clients that do not support it to ignore NewSessionTicket messages rather than fail.

---

## 12. Review Questions

1. How is a resumption PSK derived? HKDF-Expand-Label(resumption_master_secret, "resumption", ticket_nonce, Hash.length).

2. Which TLS 1.3 message carries the ticket? NewSessionTicket, sent after the handshake.

3. Which mode preserves forward secrecy? psk_dhe_ke.

4. Name two 0-RTT anti-replay defenses. Single-use tickets and ClientHello recording; freshness checks are a third.

5. Why should a resuming client also send a key_share? So a server that declines the PSK can perform a full handshake without another round trip.

---

## 13. Security Analysis

Resumption is a trade-off between performance and security. It saves a round trip and a signature verification, but it introduces a long-lived secret and a new set of state-management requirements. The main risk is that ticket keys or resumption secrets are treated as less important than the long-term private key, when in fact they can decrypt resumed sessions.

Ticket rotation limits exposure. A stateful server can revoke a ticket by deleting it; a stateless server must wait for expiry unless it maintains a blocklist. Both need monitoring for unusual resumption patterns, which may indicate stolen tickets.

0-RTT adds replay risk that no amount of ticket hygiene fully removes in a distributed system. Applications must decide which requests are safe to repeat. See [[Replay-Protection]] and [[PSK]].

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 5077: Transport Layer Security Session Resumption Without Server-Side State](https://www.rfc-editor.org/rfc/rfc5077) — IETF, 2008. Accessed 2026-11-24.
- [RFC 8470: Using Early Data in HTTP](https://www.rfc-editor.org/rfc/rfc8470) — IETF, 2018. Accessed 2026-11-24.
- [NIST SP 800-52 Rev. 2: Guidelines for the Selection, Configuration, and Use of Transport Layer Security Implementations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-52r2.pdf) — NIST, 2019. Accessed 2026-11-24.
