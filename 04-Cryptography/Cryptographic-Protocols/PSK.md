---
title: Pre-Shared Keys in TLS
aliases:
  - TLS PSK
  - Pre-Shared Key
tags:
  - cryptography
  - protocols
  - tls
  - keys
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Pre-Shared Keys in TLS

> [!info]+ Key idea
>
> A TLS 1.3 PSK is a symmetric secret known to both endpoints. It can come from an earlier connection or from out-of-band provisioning, and it authenticates through a binder in the ClientHello and the Finished messages. Its security depends entirely on having enough entropy.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. What a PSK Does

A pre-shared key is a symmetric secret established before the current handshake. TLS 1.3 uses it for two purposes:

- authentication, because only a party that knows the PSK can produce a valid binder and Finished;
- key derivation, because the PSK is an input to the first stage of the key schedule.

RFC 8446 unified the older TLS 1.2 PSK cipher suites and ticket-based resumption into a single PSK exchange. PSKs can also be provisioned externally, for example in constrained devices or enterprise systems. See [[Session-Resumption]].

---

## 2. Two Kinds of PSK

Resumption PSKs come from the resumption master secret of a previous handshake and a ticket_nonce:

$$
\text{PSK} =
\text{HKDF-Expand-Label}(\text{resumption\_master\_secret},
\text{''resumption''}, \text{ticket\_nonce}, \text{Hash.length})
$$

External PSKs are provisioned by some out-of-band process. The identity and the KDF hash algorithm must also be provisioned, because the TLS handshake does not negotiate them. RFC 8446 requires that the KDF hash be associated with the PSK.

The distinction matters operationally. A resumption PSK is automatically fresh and has a defined lifetime; an external PSK may be static and reused for years, which is risky.

---

## 3. The Binder

The pre_shared_key extension in ClientHello contains a list of identities and a binder for each. The binder proves knowledge of the corresponding PSK without revealing it.

$$
\text{binder\_key} =
\text{Derive-Secret}(\text{Early Secret}, \text{''res binder''}, '')
$$

For external PSKs the label is "ext binder". The binder is:

$$
\text{binder} = \text{HMAC}(\text{binder\_key},
\text{Transcript-Hash}(\text{ClientHello prefix}))
$$

The prefix ends just before the binder list. Because the binder covers the earlier extensions, an attacker cannot change the offered cipher suites, key share, or version list without invalidating it. The extension must therefore appear last in ClientHello. A server recomputes the binder and compares it with a constant-time comparison.

Multiple PSKs can be offered. The server selects one and echoes its index in ServerHello. Each binder is computed with the same ClientHello prefix but a different binder_key.

---

## 4. Key Exchange Modes

The psk_key_exchange_modes extension states what the client supports.

- psk_ke: PSK only. No key share is used for the handshake secret, so there is no forward secrecy.
- psk_dhe_ke: PSK combined with (EC)DHE. The server sends a key_share and the connection is forward secret.

RFC 9325 recommends that servers select psk_dhe_ke and respond with a key_share. Clients offering a PSK should also send a key_share so that a server declining resumption can fall back to a certificate handshake without an extra round trip.

---

## 5. The Key Schedule With PSK

The PSK feeds the first HKDF-Extract:

$$
\text{Early Secret} = \text{HKDF-Extract}(0, \text{PSK})
$$

$$
\text{Handshake Secret} =
\text{HKDF-Extract}(\text{Derive-Secret}(\text{Early Secret}, \text{''derived''}, ''), \text{DHE})
$$

When psk_ke is used, the DHE input is a zero string of Hash.length bytes. The schedule still works and produces keys, but those keys are only as forward-secret as the PSK. If the PSK is later stolen, all recorded traffic protected under it can be decrypted.

When psk_dhe_ke is used, a fresh ephemeral secret is mixed in, so stealing the PSK later does not reveal past sessions. See [[Perfect-Forward-Secrecy-TLS]] and [[HKDF-in-TLS]].

---

## 6. Entropy Requirements

This is the most important operational point about PSKs. RFC 8446 explicitly warns:

- A PSK derived from a password or other low-entropy source is subject to offline dictionary attacks against the binder.
- An attacker who observes a handshake can test guessed PSKs by recomputing the binder.
- TLS PSK authentication is not a strong password-authenticated key exchange, even when combined with Diffie-Hellman.

Therefore a TLS PSK must be generated randomly with at least 128 bits of entropy. Use `secrets.token_bytes(32)` or an equivalent CSPRNG. Do not use a human password, a SID, a serial number, or a hash of a guessable value.

If a protocol must authenticate with a password, use a proper PAKE construction rather than TLS PSKs. This is outside TLS 1.3's design.

---

## 7. 0-RTT and PSK

A PSK is also the basis of 0-RTT early data. The early traffic secret is:

$$
\text{client\_early\_traffic\_secret} =
\text{Derive-Secret}(\text{Early Secret}, \text{''c e traffic''}, \text{ClientHello})
$$

Because it depends only on the PSK and the ClientHello, an attacker who records the first flight can replay it. The server's fresh random is not yet known. Servers must use single-use tickets, ClientHello recording, or freshness checks. Applications should allow early data only for idempotent actions. See [[Replay-Protection]].

---

## 8. Lifecycle and Rotation

A PSK should have a defined lifetime. For resumption PSKs this comes from ticket_lifetime and server key rotation. For external PSKs the operator must define it.

- Rotate external PSKs on a schedule and after any suspected compromise.
- Use different PSKs for different services so that one compromise stays local.
- Erase old PSKs from both client and server stores when they expire.
- Do not log PSK values or include them in diagnostics.

Because PSKs are symmetric, both endpoints are equally capable of impersonating each other. A compromised client can act as the server to another client if the same PSK is shared broadly. This is a fundamental difference from certificate-based authentication, where the private key is usually held only by the server.

---

## 9. Practical Example

```python
import secrets
import hmac
import hashlib

psk = secrets.token_bytes(32)                 # 256 bits of entropy
early_secret = hmac.new(b"\x00" * 32, psk, hashlib.sha256).digest()
binder_key = hmac.new(early_secret, b"tls13 res binder\x00\x00", hashlib.sha256).digest()
binder = hmac.new(binder_key, b"client_hello_prefix", hashlib.sha256).digest()
print(binder.hex())
```

Objective: illustrate the binder computation at a conceptual level. Dependencies: Python 3.11 standard library. The HkdfLabel encoding is abbreviated here; a real implementation must use the structure from RFC 8446 with the correct length and label fields. Illustrative code, not executed here. Never derive a PSK from a password as in this toy example's structure; the random generation is the only secure part.

Common errors: using `hashlib.sha256(psk)` as a KDF, reusing a PSK across unrelated services, comparing binders with `==`, and forgetting to bind the KDF hash to the PSK identity.

---

## 10. Summary

TLS 1.3 PSKs authenticate through binders and Finished messages and seed the key schedule at its first stage. Resumption PSKs come from a previous session, while external PSKs must be provisioned with an identity and hash. Only psk_dhe_ke provides forward secrecy. The absolute requirement is high entropy: low-entropy PSKs are vulnerable to offline guessing despite the protocol's correct structure.

---

## 11. Worked Example: Two Binders in One ClientHello

A client remembers two tickets from earlier sessions: one negotiated with SHA-256 and one with SHA-384. It offers both in the pre_shared_key extension of a new ClientHello. Because the KDF hash is tied to each PSK, the client computes two different binder_keys and two different binders over the same ClientHello prefix.

The server holds the SHA-256 PSK but not the SHA-384 one. It recomputes only the first binder and finds a match. It selects that identity by index in ServerHello and ignores the other offer. Had the attacker modified any extension before the binder list, neither binder would have matched and the server would have aborted or fallen back to a certificate handshake.

Now suppose the offered key was a human password with 30 bits of entropy. An attacker who records the ClientHello can try guesses offline, recomputing the binder for each until one matches. Finding the key takes seconds or hours, not years. The attacker can then derive all the traffic secrets. This is why RFC 8446 warns that TLS PSK authentication is not a strong password-authenticated key exchange and why PSKs must come from a CSPRNG.

Finally, consider a server that accepts the PSK but sends no key_share. The resumed connection has no forward secrecy: an attacker who later obtains the PSK can decrypt the recorded traffic. With psk_dhe_ke and a fresh share, the PSK alone is insufficient.

---

## 12. Frequently Asked Questions

Where do external PSKs come from? They are provisioned by an out-of-band process, such as a device management system. The identity and KDF hash must be provisioned with the key, because TLS does not negotiate them.

Can a PSK be reused across connections? Yes, but each reuse weakens the security story. Resumption PSKs from tickets are naturally single-use in well-designed systems; external PSKs should be rotated.

Does a PSK authenticate the client as well as the server? Both sides prove knowledge of the same key, so authentication is symmetric. This is different from a certificate, which proves a specific identity.

What is a binder key? A key derived from the PSK and used only to MAC the ClientHello prefix. It is not used to protect traffic.

Why must pre_shared_key be the last extension? Because the binder covers all preceding bytes. Adding an extension after it would invalidate the binder.

Can a PSK be used for 0-RTT? Yes, if the ticket includes the early_data extension. The resulting data is not forward secret and is replayable across connections.

Does PSK-only mode still use HKDF? Yes. A zero string fills the DHE input at the second extract, so the schedule still produces keys.

---

## 13. Review Questions

1. Write the resumption PSK derivation. HKDF-Expand-Label(resumption_master_secret, "resumption", ticket_nonce, Hash.length).

2. What does a binder prove? Knowledge of the PSK by the client.

3. Which PSK mode provides forward secrecy? psk_dhe_ke.

4. Why is a password a bad PSK? Offline dictionary attacks against the binder.

5. What must be provisioned with an external PSK? The identity and the KDF hash algorithm.

---

## 14. Security Analysis

The security of a PSK handshake is bounded by the entropy and lifetime of the key. A high-entropy, short-lived key gives strong authentication and clean forward secrecy when combined with DHE. A low-entropy or long-lived key gives an attacker offline guessing opportunities and a large window of compromise.

Binders are computed with HMAC, so an attacker cannot forge them without the key, but they do permit offline guessing. Constant-time comparison on the server prevents timing leaks that could make guessing easier. See [[Timing-Safe-Comparison]].

Symmetric authentication also means either party can impersonate the other. If a PSK is shared among many clients, a compromised client can act as the server to the others. Certificates avoid this because the private key is held by one party. For this reason, PSKs are best used for resumption between the same two endpoints or for tightly controlled device provisioning.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — IETF, 2010. Accessed 2026-11-24.
- [RFC 4086: Randomness Requirements for Security](https://www.rfc-editor.org/rfc/rfc4086) — IETF, 2005. Accessed 2026-11-24.
- [NIST SP 800-56C Rev. 2: Recommendation for Key Derivation Methods](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Cr2.pdf) — NIST, 2020. Accessed 2026-11-24.
