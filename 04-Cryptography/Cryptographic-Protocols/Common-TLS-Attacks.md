---
title: Common TLS Attacks
aliases:
  - TLS Attack Survey
  - TLS Vulnerabilities
tags:
  - cryptography
  - protocols
  - tls
  - attacks
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Common TLS Attacks

> [!info]+ Key idea
>
> Most attacks on TLS exploit negotiation, legacy options, or implementation mistakes rather than the core ciphers. TLS 1.3 removes the protocols that enabled many of them, but configuration and code quality still determine real-world security.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Scope

Module 6 contains detailed attack notes such as [[Bleichenbacher-Attack]], [[Padding-Oracle-Attacks]], [[CRIME-and-BREACH]], [[Logjam]], and [[Weak-DH-Parameter-Attacks]]. This note surveys the TLS-specific ones, explains the protocol lesson of each, and is deliberately not a replacement for those deeper analyses. [[Common-TLS-Attacks]] in this module links to them.

---

## 2. Negotiation and Downgrade Attacks

### POODLE

POODLE exploited weak CBC padding validation in SSL 3.0. Attackers forced a downgrade from TLS to SSL 3.0 by blocking handshake attempts. The fix was to disable SSL 3.0 entirely, formalized in RFC 7568. Lesson: a protocol with an unfixable design flaw must be removed, not patched. [[POODLE]] gives the full mechanism.

### FREAK and Logjam

FREAK forced export-grade RSA keys; Logjam forced 1024-bit Diffie-Hellman parameters. Both relied on manipulating the cipher-suite or group negotiation. TLS 1.3 removed export suites and weak groups, and RFC 9325 requires at least 2048-bit DH for finite-field exchanges. [[Logjam]] and [[Weak-DH-Parameter-Attacks]] cover the math and precomputation.

### Version Downgrade

An attacker can strip strong versions from an offer. TLS 1.3 defends with supported_versions and the DOWNGRD sentinel. See [[Downgrade-Attacks]].

---

## 3. Compression Attacks

CRIME exploited TLS-level compression: an attacker who could inject chosen plaintext into a compressed stream observed the compressed length and inferred secret bytes. BREACH applied the same idea to HTTP compression, which TLS cannot fix. TLS 1.3 removed TLS compression. RFC 9325 recommends against TLS 1.2 compression and discusses certificate compression separately, noting that CRIME-style attacks do not apply to it. See [[CRIME-and-BREACH]].

---

## 4. CBC and Padding Attacks

BEAST attacked predictable initialization vectors in TLS 1.0 CBC. Lucky Thirteen used timing differences in TLS CBC padding checks to build a padding oracle. TLS 1.3 allows only AEAD suites, so neither class applies. TLS 1.2 users should prefer AES-GCM and use encrypt_then_mac if CBC is unavoidable. See [[Padding-Oracle-Attacks]].

---

## 5. RSA Key Transport Attacks

Bleichenbacher's attack against PKCS#1 v1.5 padding in TLS 1.2 static RSA allowed an attacker to decrypt chosen ciphertexts by observing server behavior. ROBOT showed the attack was still practical against some implementations years later. TLS 1.3 removed static RSA key transport entirely; RSA is used only with PSS signatures. See [[Bleichenbacher-Attack]] and [[ROBOT-Attack]].

---

## 6. Implementation Vulnerabilities

### Heartbleed

Heartbleed was a buffer over-read in OpenSSL's TLS heartbeat extension. A malformed length field caused the server to return memory contents, potentially including private keys and session secrets. It was a memory-safety bug, not a cryptographic break, but it demonstrated that TLS endpoints concentrate high-value secrets. The response included better parsing discipline and wider use of memory-safe implementations. [[Heartbleed]] covers details.

### Invalid Signature and Certificate Validation Failures

Some implementations accepted signatures from an unverified key, skipped hostname checks, or accepted certificates with invalid chains. These failures defeat authentication even when the cryptography is sound. [[Certificate-Validation-Failures]] and [[Invalid-Signature-Verification]] are in Module 6; [[Certificate-Verification]] in this module gives the correct procedure.

### Nonce Reuse

Reusing an AEAD nonce under one key can destroy both confidentiality and integrity. TLS 1.3 avoids this with implicit sequence numbers and key updates. Implementations that reset sequence numbers without changing keys, or that reuse ticket nonces, reintroduce the problem. [[Nonce-Reuse-Attacks]] covers the general case.

---

## 7. Cross-Protocol and Configuration Attacks

- ALPACA exploited servers that hosted multiple protocols on one certificate and failed to enforce ALPN. See [[TLS-Extensions]].
- DROWN used an SSLv2-enabled server sharing a key with a TLS server.
- Triple handshake abused TLS 1.2 renegotiation and resumption to create unknown key shares. RFC 7627's extended_master_secret fixed it.
- Misissued certificates from compromised CAs undermined trust broadly. Certificate transparency and pinning are mitigations; see [[Certificate-Pinning]].

RFC 9325 addresses these with strict TLS, ALPN enforcement, uniform configuration across servers, and restrictions on fallback.

---

## 8. Which Attacks TLS 1.3 Stops

| Attack | Stopped by TLS 1.3? | Mechanism |
|---|---|---|
| POODLE | Yes | SSL 3.0 not negotiable |
| BEAST | Yes | AEAD only, no CBC |
| Lucky Thirteen | Yes | AEAD only, uniform errors |
| CRIME | Yes | Compression removed |
| BREACH | No | Application-layer compression |
| Bleichenbacher/ROBOT | Yes | Static RSA removed |
| FREAK/Logjam | Yes | Weak parameters removed |
| DROWN | Yes | SSL 2 removed |
| Heartbleed | No | Implementation bug |
| 0-RTT replay | No | Only mitigated operationally |
| Misissued certificate | No | PKI governance issue |

The table makes the central point: protocol redesign removes a whole class of attacks, but implementation and operational problems remain.

---

## 9. Defensive Summary

For modern deployments:

- prefer TLS 1.3 and configure TLS 1.2 strictly if it must be supported;
- disable all legacy versions and NULL, RC4, export, and CBC suites;
- use AEAD suites with forward secrecy;
- validate certificates and hostnames with a maintained library;
- consider certificate transparency monitoring and selective pinning;
- keep ticket lifetimes short and rotate ticket keys;
- avoid 0-RTT unless the application specification defines safe uses;
- keep libraries patched and fuzz custom parsers.

[[TLS-Configuration-and-Testing]] provides tools to verify these choices locally.

---

## 10. Summary

TLS attacks cluster around negotiation, legacy algorithms, and implementation errors. TLS 1.3 eliminates most protocol-level targets by removing options and encrypting the handshake, but application-layer compression, 0-RTT replay, certificate misissuance, and coding bugs remain. Understanding each attack's mechanism explains why the modern design looks the way it does.

---

## 11. Worked Example: Reconstructing a Downgrade

Imagine an observer sees a client offer TLS 1.3 and TLS 1.2, followed by a ServerHello selecting TLS 1.2. Is this an attack? The answer depends on two observable facts.

First, inspect the last eight bytes of ServerHello.random. If they are `44 4F 57 4E 47 52 44 01`, the server is TLS 1.3-capable and was forced down; a TLS 1.3 client must abort with illegal_parameter. If the bytes are ordinary randomness, the server may simply be old. Second, inspect the Finished exchange. In TLS 1.2 with ephemeral ciphers, ServerKeyExchange is signed over both randoms and the DH parameters. If an attacker altered the version list or removed extensions, the client's and server's transcripts differ, and the Finished MACs will not match.

This two-stage check illustrates the design philosophy. The sentinel is a fast, specific signal; the transcript MAC is the general backstop. Neither alone is sufficient in every case. The sentinel only exists for older-version negotiations, and static RSA cipher suites do not have a signature covering the randoms.

A similar exercise applies to cipher suites. If a client offered AES-GCM and CBC and the server selected CBC, check whether the client policy allowed CBC at all. If it did not, the offer was modified. In TLS 1.3 the question cannot arise, because every registered suite is AEAD.

---

## 12. Security Analysis: What Remains After TLS 1.3

The table earlier in this note shows which historical attacks TLS 1.3 eliminates. The residual risks deserve emphasis.

0-RTT replay cannot be fixed inside the handshake. Early data is encrypted under keys that do not depend on the server's fresh random, so a recorded first flight is indistinguishable from a new one. Server-side defenses are operational and imperfect across large fleets. Applications must restrict early data to idempotent operations, as discussed in [[Replay-Protection]].

Certificate misissuance is a PKI governance problem. A client that trusts hundreds of CAs accepts any certificate from any of them for any name. Certificate transparency makes misissuance detectable, and pinning can prevent acceptance in controlled deployments, but neither is part of TLS itself. See [[Certificate-Pinning]].

Implementation bugs remain the largest practical category. A parser that trusts a length field, a signature check that uses the wrong key, or a PRNG that produces predictable nonces defeats a perfect protocol. Heartbleed was a memory-safety bug, not a cryptographic failure, yet it exposed the most sensitive secrets a TLS endpoint holds. The response is disciplined parsing, memory-safe languages where possible, fuzzing, and prompt patching.

Application-layer compression such as BREACH is outside TLS's control. TLS 1.3 removed TLS-level compression, but HTTP compression still allows secret-dependent length changes. Mitigation belongs in the application.

---

## 13. Defensive Testing Checklist

- Confirm the negotiated version is TLS 1.3 or a strictly configured TLS 1.2.
- List the offered and selected cipher suites; reject anything non-AEAD.
- Confirm the downgrade sentinel behavior with a local TLS 1.2-only client.
- Verify hostname and chain validation with a deliberately wrong certificate.
- Check that weak suites are refused rather than silently replaced.
- Confirm ticket lifetimes and rotation policy.
- Disable 0-RTT unless the application has an explicit safe-use specification.
- Keep libraries current and monitor advisories.

Every item can be tested locally with the tools in [[TLS-Configuration-and-Testing]]. Use only lab certificates and localhost.

---

## 14. Frequently Asked Questions

Which TLS attacks still work against TLS 1.3? Mostly implementation and operational ones. Parsing bugs, bad randomness, misissued certificates, and 0-RTT replay are not removed by the protocol redesign. Cross-protocol confusion such as ALPACA is also possible if ALPN is not enforced.

Did TLS 1.3 fix Heartbleed? It did not need to. Heartbleed was a bug in one implementation's heartbeat extension. The lesson was that TLS endpoints hold valuable secrets, so memory safety and parser discipline matter as much as algorithm choice.

Why remove compression instead of fixing it? CRIME exploited the interaction of compression with attacker-controlled plaintext. TLS-level compression was rarely useful, and HTTP compression still reintroduced the problem as BREACH. Removing the feature was simpler and safer than constraining it.

What is the practical risk of 0-RTT replay? It depends on the application. A repeated GET request that only reads data may be harmless. A repeated request that transfers money is not. RFC 9325 says applications should avoid 0-RTT unless a specification defines when it is safe.

Can a downgrade attacker force TLS 1.2 against a TLS 1.3 server? The attacker can block TLS 1.3 offers, but a TLS 1.3-capable server that negotiates TLS 1.2 writes a DOWNGRD sentinel, and the transcript MAC detects other modifications. Older clients and static RSA suites reduce this protection, which is why TLS 1.2 must be configured carefully.

Is certificate pinning a defense against TLS attacks? It defends against misissued certificates from trusted CAs, not against implementation bugs or nonce reuse. It also creates availability risks, as HPKP showed.

Does a strong cipher suite protect against Logjam? Not by itself. Logjam manipulated the group negotiation to force 1024-bit DH. The defense is removing weak groups and authenticating the negotiation, not changing the symmetric cipher.

Where should a reader go for full attack mechanics? Module 6 contains dedicated notes for each attack family, including padding oracles, Bleichenbacher, and weak DH parameters. This note surveys why each influenced TLS design.

---

## 15. Review Questions

1. Which TLS 1.3 design change stops BEAST and Lucky Thirteen? AEAD-only cipher suites remove CBC and its padding logic.

2. Why was disabling SSL 3.0 the response to POODLE? The padding flaw was inherent in the protocol version, so patching implementations was unreliable.

3. What does the DOWNGRD sentinel look like for TLS 1.2? The last eight bytes of ServerHello.random are 44 4F 57 4E 47 52 44 01.

4. Which attack class remains unsolved by TLS 1.3? Replay of 0-RTT early data across connections, plus implementation and PKI failures.

5. Why is ALPN enforcement a security control? Failure to enforce it enables cross-protocol attacks such as ALPACA when one host serves several protocols.

---

## 16. Additional Questions

What made export-grade attacks possible? Deliberately weakened keys and parameters were negotiable for regulatory reasons. FREAK and Logjam manipulated the negotiation to select them, and implementations accepted the result.

How does the Finished exchange detect negotiation tampering? The master secret and transcript hash depend on the offered and selected values. An attacker who changes them causes the two sides to compute different Finished MACs.

Why is SSL stripping not listed here? It is an application-layer downgrade where the initial request is plaintext and TLS is never negotiated. Strict transport policies such as HSTS address it; RFC 9325 calls this strict TLS.

Are all TLS 1.3 implementations safe from these attacks? Only if configured and coded correctly. For example, a server that accepts a legacy version despite advertising TLS 1.3 still exposes downgrade behavior. Configuration matters as much as protocol version.

Where can a reader practice detection safely? [[TLS-Configuration-and-Testing]] describes a local lab with self-signed certificates. Never replay or downgrade traffic against systems you do not own.

---

## References

- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 7457: Summarizing Known Attacks on Transport Layer Security and Datagram TLS](https://www.rfc-editor.org/rfc/rfc7457) — IETF, 2015. Accessed 2026-11-24.
- [RFC 7568: Deprecating Secure Sockets Layer Version 3.0](https://www.rfc-editor.org/rfc/rfc7568) — IETF, 2015. Accessed 2026-11-24.
- [NIST SP 800-52 Rev. 2: Guidelines for the Selection, Configuration, and Use of Transport Layer Security Implementations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-52r2.pdf) — NIST, 2019. Accessed 2026-11-24.
