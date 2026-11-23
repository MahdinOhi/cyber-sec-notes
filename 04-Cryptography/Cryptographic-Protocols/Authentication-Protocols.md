---
title: Authentication Protocols
aliases:
  - Entity Authentication
  - Challenge Response Protocols
tags:
  - cryptography
  - protocols
  - authentication
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Authentication Protocols

> [!info]+ Key idea
>
> Authentication protocols prove that a peer controls a specific secret or private key, and that the proof belongs to the current conversation. TLS authenticates with signatures over a transcript or with a PSK binder, not by sending passwords or keys.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. What Authentication Means

Authentication answers the question "who or what is on the other end". Two flavors are common.

- Entity authentication: a principal convinces another that it is a specific identity at this moment.
- Data-origin authentication: a message carries proof of who produced it. Digital signatures provide this directly; MACs provide it only among parties sharing the key.

Authentication is not authorization. A valid certificate proves control of a key bound to a name; it does not prove that the holder may perform a particular action. Nor is authentication confidentiality. A peer can be strongly authenticated while the data is sent in cleartext, although good protocols provide both.

The foundational distinctions are developed in [[Authentication]], [[Authentication-vs-Integrity]], and [[MAC-vs-Digital-Signature]].

---

## 2. Credentials and Proofs

A protocol needs a credential (something the claimant has) and a proof (something the claimant computes to demonstrate possession).

| Credential | Proof | Verifier needs |
|---|---|---|
| Private key | Signature over challenge and transcript | Corresponding public key, often in a certificate |
| Symmetric key | MAC over challenge and transcript | Same symmetric key |
| Password | Response derived from password | Password verifier or a PAKE exchange |
| Biometric template | Match result | Stored template and trusted sensor |
| Hardware token | Signature from secure element | Token public key |

TLS uses the first and second rows. The CertificateVerify message is a signature, and the Finished message is effectively a MAC-style proof of the shared secret. See [[Certificate-Verification]] and [[Finished-Messages]].

A credential must never be sent as the proof. Sending a password or a private key to prove possession gives the verifier and any observer the credential itself.

---

## 3. Challenge-Response

The simplest authentication mechanism is challenge-response.

```mermaid
sequenceDiagram
    participant V as "Verifier"
    participant C as "Claimant"
    V->>C: "random challenge r"
    C->>V: "Sign(sk, r || context)"
    V->>V: "Verify(pk, r || context, signature)"
```

The challenge $r$ must be fresh and unpredictable. The context should include the verifier's identity, the claimant's identity, and a protocol label so that a signature cannot be reused in another protocol. [[Nonces-and-Challenges]] explains why predictability is dangerous.

Adding identities to the signed data prevents reflection and unknown key share attacks. A response of the form $\text{Sign}(sk_C, r \| \text{''Alice to Bob''})$ cannot be replayed by Bob as proof that Alice sent a message to Mallory.

---

## 4. Mutual and One-Way Authentication

Most web connections authenticate only the server. The client remains anonymous at the TLS layer and authenticates later with a password or cookie at the application layer. This is sufficient for a public website where the server needs no knowledge of which browser is connecting.

Mutual TLS authenticates both endpoints with certificates. It is common in machine-to-machine systems, APIs, and enterprise networks. The server sends CertificateRequest, and the client replies with its own Certificate and CertificateVerify messages. See [[Mutual-TLS]].

PSK resumption authenticates both sides implicitly: each proves knowledge of the PSK, and the binder plus Finished messages confirm it. This is efficient but relies entirely on the secrecy and entropy of the PSK. RFC 8446 warns that TLS PSK authentication is not a strong password-authenticated key exchange, so low-entropy secrets are unsafe.

---

## 5. Authentication Bound to Key Exchange

A serious design error is to authenticate a peer but not the key being established. An attacker can then relay authentication messages between two honest sessions and cause the victims to share keys with the wrong parties.

The fix is to authenticate the transcript. TLS 1.3 signs a structure containing a 64-byte run of spaces, a context string such as "TLS 1.3, server CertificateVerify", a zero byte, and the transcript hash. Since the transcript includes ClientHello and ServerHello with their key shares, the signature binds the identity to the specific ephemeral key.

The 64 spaces exist for backward compatibility with TLS 1.2's padded signature format. The context string is a domain separator that prevents a signature from being used in a different protocol or role. See [[Protocol-Messages]] for the encoding rules and [[Certificate-Verification]] for the exact byte layout.

---

## 6. Certificate-Based Authentication

X.509 certificates solve the problem of distributing public keys. A certificate is a signed statement by a CA that a public key belongs to a named entity. The relying party validates the signature chain, the validity dates, the intended use, and the hostname before trusting the key.

The validation process is described in [[Certificate-Verification]] and [[Public-Key-Infrastructure]]. Important details include:

- building a path from the leaf certificate to a locally trusted root,
- checking every signature in the path,
- enforcing name constraints and basic constraints,
- checking revocation where policy requires it,
- matching the requested hostname against the certificate's subject alternative names.

A TLS client that skips hostname checking has no authentication even if every signature verifies. A certificate for `example.com` is not proof that the server is `bank.example.net`.

---

## 7. PSK and Symmetric Authentication

When two parties share a secret key, they can authenticate with a MAC. TLS 1.3 uses this in resumption.

The client computes a binder over a prefix of its own ClientHello:

$$
\text{binder} =
\text{HMAC}(\text{binder\_key},
\text{Transcript-Hash}(\text{ClientHello prefix}))
$$

with

$$
\text{binder\_key} =
\text{Derive-Secret}(\text{Early Secret}, \text{''res binder''}, '')
$$

The server, which knows the same PSK, recomputes the binder and compares it in constant time. Only a party holding the PSK could have produced it. The server's Finished message then proves that it also derived the same traffic keys.

The PSK must have high entropy. An attacker who observes the handshake can test guessed PSKs offline against the binder, so a password is not a safe PSK. See [[PSK]] and [[Timing-Safe-Comparison]].

---

## 8. Real-World Authentication Failures

Authentication protocols fail in repeatable ways.

- Accepting a certificate without checking the hostname. Some libraries require both `CERT_REQUIRED` and `check_hostname = True`; setting only one leaves a gap.
- Trusting any CA in a large default trust store when the application only needs one issuer. Pinning or a restricted trust store reduces exposure; see [[Certificate-Pinning]].
- Using a nonce that the attacker can predict, allowing precomputation of a response.
- Omitting the context string so a signature from another protocol is accepted.
- Comparing MACs with a non-constant-time function, leaking information through timing.
- Confusing authentication with authorization and granting access based on a valid certificate alone.

[[Common-TLS-Attacks]] and Module 6 cover concrete incidents that resulted from such mistakes.

---

## 9. Authentication in Python

The following example shows the two checks a TLS client must perform. It is illustrative and not executed here.

```python
import ssl

ctx = ssl.create_default_context()
# create_default_context already sets these, shown explicitly for clarity.
ctx.verify_mode = ssl.CERT_REQUIRED
ctx.check_hostname = True

# Optional: restrict trust to one CA instead of the system store.
# ctx.load_verify_locations(cafile="lab-ca.pem")

with ctx.wrap_socket(socket.create_connection(("example.test", 443)),
                     server_hostname="example.test") as tls:
    peer_cert = tls.getpeercert()
    print(peer_cert["subjectAltName"])
```

Objective: show that trust chain validation and hostname validation are separate settings. Dependencies: Python 3.11 and a local `socket` import. The hostname passed to `wrap_socket` must match the name in the certificate. In a lab, load a locally generated `lab-ca.pem` and use a local hostname; see [[TLS-Configuration-and-Testing]]. Common errors: passing an IP address when the certificate only has a DNS name, and using `ssl._create_unverified_context()` outside a lab.

---

## 10. Summary

Authentication protocols prove possession of a credential using a fresh challenge and a context-bound proof. Security requires that the proof be tied to the specific key exchange and session, that identities be included, and that credentials never be transmitted as proofs. TLS 1.3 achieves this with signatures over transcript hashes and with PSK binders, and it separates these proofs from the key confirmation provided by Finished messages.

---

## 11. Frequently Asked Questions

Does a valid certificate prove a user identity? No. It proves control of a key bound to a name. User authentication is a separate application step.

Why must a challenge be unpredictable? Otherwise the attacker can obtain a response to a guessed challenge in advance and replay it.

What is a PAKE? A password-authenticated key exchange, designed so that a low-entropy password resists offline guessing. TLS PSK authentication is not a PAKE.

What are TLS 1.3 authentication messages? Certificate, CertificateVerify, and Finished. PSK handshakes omit the first two.

Why is role separation important? A signature from a client must not be accepted as a server signature. TLS uses different context strings.

Does encryption provide authentication? No. Unauthenticated encryption is malleable; TLS uses AEAD.

Can mutual TLS replace application login? Only for machine identities. A human user still needs user-level authentication.

---

## 12. Review Questions

1. What does CertificateVerify sign? A structure with 64 spaces, a role-specific context, a zero byte, and the transcript hash.

2. What does a PSK binder prove? Knowledge of the PSK by the client.

3. Why bind the identity to the key exchange? To prevent key substitution and unknown key share attacks.

4. Which check is often forgotten? Hostname validation after chain validation.

5. What does Finished prove in PSK mode? That the peer knows the PSK and derived the same transcript-bound secrets.

---

## 13. Security Analysis

Authentication fails when proof is not bound to context. A signature over a bare nonce, a MAC computed with a shared key in both directions, or a certificate accepted without hostname checking all leave gaps an attacker can exploit. TLS 1.3 closes them with transcript hashing, directional secret labels, and role-specific context strings.

Trust policy is a separate layer. A client that trusts a large set of CAs accepts any of them for any name. Pinning and restricted trust stores narrow this, as [[Certificate-Pinning]] explains. The protocol cannot decide which CAs an application should trust.

Implementation errors are common. Comparing MACs with non-constant-time functions leaks information. Accepting a warning-level validation result lets an attacker continue after a failure. Using the intermediate's key to verify a leaf signature accepts attacker-supplied credentials. Each maps to a check described in [[Certificate-Verification]].

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [NIST SP 800-63B: Digital Identity Guidelines, Authentication and Authenticator Management](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-63b.pdf) — NIST, 2017. Accessed 2026-11-24.
- [Python ssl documentation](https://docs.python.org/3/library/ssl.html) — Python Software Foundation, current. Accessed 2026-11-24.
