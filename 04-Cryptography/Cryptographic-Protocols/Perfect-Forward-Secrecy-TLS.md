---
title: Perfect Forward Secrecy in TLS
aliases:
  - TLS PFS
  - Forward Secrecy in TLS
tags:
  - cryptography
  - protocols
  - tls
  - key-management
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Perfect Forward Secrecy in TLS

> [!info]+ Key idea
>
> Forward secrecy means that stealing a long-term private key today does not decrypt traffic recorded yesterday. TLS 1.3 obtains it by requiring ephemeral Diffie-Hellman for certificate handshakes and by recommending PSK combined with DHE for resumption.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Definition and Threat Model

Forward secrecy, also called perfect forward secrecy, is defined in [[Forward-Secrecy-DH]] and [[Perfect-Forward-Secrecy]]. The threat is retrospective decryption: an attacker records ciphertext now and later obtains a key.

Which key the attacker obtains matters.

- If the attacker gets a long-term server signing key, forward secrecy should protect all past sessions.
- If the attacker gets a session key, only that session is exposed.
- If the attacker gets a resumption master secret or ticket-encryption key, sessions derived from it may be exposed unless DHE was also used.

An attacker who compromises an endpoint completely and continuously can read everything going forward; no protocol can prevent that. Forward secrecy limits the past, not the future.

---

## 2. How TLS 1.3 Achieves It

In a certificate-based TLS 1.3 handshake, the server generates a fresh ephemeral X25519 or ECDHE key pair for every connection. The private part exists only in memory for that handshake. The shared secret feeds the key schedule at the second extract stage.

$$
\text{Handshake Secret} =
\text{HKDF-Extract}(\text{Derive-Secret}(\text{Early Secret}, \text{''derived''}, ''), \text{DHE})
$$

The certificate's private key signs the transcript to authenticate the exchange, but it never encrypts data and never derives the shared secret. An attacker who later steals the signing key can impersonate the server in future connections but cannot reconstruct past DHE secrets. See [[Key-Share]] and [[Certificate-Verification]].

The ephemeral private key must be erased after the handshake. An implementation that writes it to disk, logs it, or keeps it in a long-lived pool loses forward secrecy even though the protocol is correct.

---

## 3. What TLS 1.2 Did Wrong

TLS 1.2 allowed static RSA key transport: the client generated a premaster secret and encrypted it with the server's RSA public key. If an attacker recorded the handshake and later obtained the RSA private key, it could decrypt the premaster secret, derive the master secret, and decrypt the whole connection.

TLS 1.2 also allowed static DH cipher suites, where the server's DH private key was long-lived. TLS 1.3 removed both categories. RFC 9325 recommends against static RSA and static DH for TLS 1.2 as well. [[SSL-and-TLS-History]] describes the incidents that led to this change.

---

## 4. Resumption and PFS

Resumption creates a subtle exception. The resumption PSK comes from an earlier connection's resumption master secret. If a new handshake uses psk_ke only, the new session's keys depend solely on that PSK. An attacker who obtains the resumption secret can decrypt all sessions resumed from it.

If the handshake uses psk_dhe_ke, a fresh ephemeral share is mixed in:

$$
\text{Handshake Secret} =
\text{HKDF-Extract}(\text{Derive-Secret}(\text{Early Secret}, \text{''derived''}, ''), \text{fresh DHE})
$$

Stealing the PSK later is then insufficient. RFC 9325 recommends psk_dhe_ke and recommends that servers respond with a key_share on resumption. See [[PSK]] and [[Session-Resumption]].

---

## 5. 0-RTT Has No Forward Secrecy

Early data is encrypted with client_early_traffic_secret, which derives only from the PSK and the ClientHello. The server's fresh contribution is not yet available. RFC 8446 states plainly that 0-RTT data is not forward secret.

This is another reason to restrict 0-RTT to idempotent, low-sensitivity operations. An attacker who records the early data and later obtains the ticket or PSK can decrypt it. See [[Replay-Protection]].

---

## 6. Ticket Key Rotation

Stateless servers encrypt session tickets with a ticket-encryption key. If that key is long-lived, an attacker who steals it can decrypt tickets and derive PSKs for many sessions, effectively undoing forward secrecy for those resumptions.

RFC 9325 recommends:

- ticket-encryption keys at least as strong as the TLS cipher suite;
- regular rotation, for example weekly;
- destruction of old keys at the end of their validity period;
- ticket lifetimes shorter than the key rotation period.

A stateful server can simply delete ticket records to revoke them, but must protect the database. Both designs need a defined lifetime policy.

---

## 7. KeyUpdate Within a Connection

Forward secrecy is about long-term key compromise, but long connections also need key rotation. TLS 1.3's KeyUpdate derives a new application traffic secret from the current one. The update is a one-way chain: knowing $S_N$ lets an attacker compute $S_{N+1}$ and later generations, but not $S_{N-1}$, so earlier traffic remains protected. The connection should be re-established periodically to obtain fresh DHE entropy. See [[AEAD-in-TLS]].

---

## 8. Hybrid Post-Quantum Exchange

Quantum computers running Shor's algorithm would break ECDH and RSA, which would undermine the forward secrecy of recorded TLS traffic if it was captured today and decrypted in the future. Hybrid key exchange combines a classical ECDH secret with a post-quantum KEM secret so that the result is secure if either component remains unbroken.

RFC 9954 (July 2026) gives a concatenation-based construction for this purpose. It is published as an Informational RFC and is not a standards-track specification. The shared secrets from the component algorithms are concatenated and inserted into the TLS 1.3 key schedule in place of the ordinary asymmetric shared secret, so the key schedule itself does not change. The construction requires fixed-length component outputs.

Specific hybrid groups and their standardization status must be checked against current IANA and IETF sources. See [[Hybrid-Post-Quantum-Key-Exchange]].

---

## 9. Verifying PFS Locally

```bash
openssl s_client -connect localhost:8443 -tls1_3 -ciphersuites TLS_AES_128_GCM_SHA256
```

Objective: confirm that a local server selects an ephemeral key exchange in TLS 1.3. Dependencies: OpenSSL 3.x and a local lab server. Expected output: the negotiated cipher suite and protocol version. OpenSSL does not print the group by default in all versions; Wireshark can show the key_share group from the ClientHello and ServerHello. Not executed here.

To demonstrate why static RSA was unsafe, inspect a TLS 1.2 static RSA handshake in a lab capture: there is no ServerKeyExchange signature, and the premaster secret is encrypted under the server's RSA public key. An attacker with the private key can decrypt it.

---

## 10. Summary

TLS 1.3 makes forward secrecy the default by removing static key exchange and requiring ephemeral shares. Resumption is forward secret only when PSK is combined with DHE, 0-RTT is never forward secret, and ticket keys must rotate to preserve the property across resumptions. Long-term signing keys authenticate but never encrypt, which is the core design decision.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 9954: Hybrid Key Exchange in TLS 1.3](https://www.rfc-editor.org/rfc/rfc9954) — IETF, July 2026. Informational, not a standards-track RFC; concatenation-based construction. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, 2016. Accessed 2026-11-24.
- [NIST SP 800-56A Rev. 3: Recommendation for Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Ar3.pdf) — NIST, 2018. Accessed 2026-11-24.
- [NIST SP 800-52 Rev. 2: Guidelines for the Selection, Configuration, and Use of Transport Layer Security Implementations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-52r2.pdf) — NIST, 2019. Accessed 2026-11-24.
