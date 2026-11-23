---
title: Downgrade Attacks
aliases:
  - Version Downgrade
  - Negotiation Downgrade
tags:
  - cryptography
  - protocols
  - attacks
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Downgrade Attacks

> [!info]+ Key idea
>
> A downgrade attack tricks two peers into using an older, weaker version or algorithm even though both support something stronger. The defense is to make every negotiated choice part of an authenticated transcript and to signal explicitly when a capable server is forced to fall back.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. What Downgrade Means

In a downgrade attack the attacker does not break the strong algorithm. It prevents the parties from using it.

The attacker typically blocks certain messages or alters the capability lists in the first unauthenticated exchange. The peers then agree on a weaker mode that the attacker can exploit. Classic examples include forcing SSL 3.0 to enable POODLE, forcing export-grade RSA or DH parameters as in FREAK and Logjam, or stripping the extension that signals support for a secure feature.

Downgrade is not limited to versions. It can target a cipher suite, a key-exchange group, a signature algorithm, an extension, or a security policy such as strict transport. The common pattern is always the same: a negotiation message that is not yet authenticated is modified so the weaker option is selected.

Related attack notes live in Module 6, especially [[Downgrade-Attacks-Crypto]], [[Weak-DH-Parameter-Attacks]], [[POODLE]], and [[Logjam]]. This note focuses on the protocol mechanism.

---

## 2. Why Negotiation Is Vulnerable

Negotiation happens at the beginning of a protocol, before there are any shared keys. The client says what it supports; the server picks something. An active attacker on the path can delete offered options.

If the client offered both TLS 1.3 and TLS 1.2 but the attacker removes TLS 1.3 from the list, the server sees only TLS 1.2. The server's reply is perfectly valid for what it saw. Unless the client later verifies that the full list of offers was received, it cannot detect the manipulation.

The fix has two parts.

- Authenticate the negotiation: include the offered and selected values in the transcript that is hashed into keys and signed or MACed at the end.
- Add explicit fallback signals: when a capable server agrees to an old version, make that fact visible to the client in a way the attacker cannot forge.

---

## 3. TLS 1.2 Downgrade Defenses

TLS 1.2 had three mechanisms worth knowing.

- The client sends a list of supported versions, and the server replies with a chosen version in the ServerHello. The Finished exchange binds these values to the handshake because the master secret depends on both randoms and the handshake messages.
- The TLS Fallback Signaling Cipher Suite Value (SCSV), defined in RFC 7507, lets a client that retries with a lower version include a special cipher suite value. A server that supports a higher version can detect the retry and abort. RFC 9325 says this is no longer needed for TLS 1.2 clients because falling back below TLS 1.2 is prohibited.
- Signature coverage in ServerKeyExchange binds the server's DH parameters and both randoms to the server's identity.

These defenses have limitations. Static RSA cipher suites do not include a ServerKeyExchange signature, so downgrade protection is weaker. TLS 1.2 also had many legacy options, which gave attackers a wide menu of weak modes.

---

## 4. TLS 1.3 Downgrade Protection

TLS 1.3 adds several layers.

### 4.1 Explicit Version Negotiation

TLS 1.3 does not use the legacy_version field for negotiation. It uses the supported_versions extension, which contains an ordered list of versions the client supports. The server selects one and echoes it in its own supported_versions extension. An attacker that strips the extension or changes the list changes the transcript, so the Finished check fails. See [[Protocol-Versioning]].

### 4.2 Downgrade Sentinels

A TLS 1.3-capable server that negotiates TLS 1.2 or below writes a fixed pattern into the last eight bytes of ServerHello.random. The bytes are ASCII "DOWNGRD" followed by one version byte.

| Negotiated version | Last eight bytes of ServerHello.random |
|---|---|
| TLS 1.2 | `44 4F 57 4E 47 52 44 01` |
| TLS 1.1 or below | `44 4F 57 4E 47 52 44 00` |

A TLS 1.3 client that receives a ServerHello indicating TLS 1.2 or below must check that the last eight bytes do not match either value. If they do, the client must abort with an illegal_parameter alert.

The mechanism works because the ServerHello.random is covered by the Finished exchange in TLS 1.2 and below when ephemeral ciphers are used. An attacker cannot simply replace the sentinel after the fact without detection. RFC 8446 notes that the protection is limited: it does not work when static RSA is used, because no signature covers the random values.

### 4.3 Fewer Weak Options

TLS 1.3 removed static RSA, static DH, custom DHE groups, compression, DSA, and all non-AEAD cipher suites. A downgrade attacker has far fewer weak modes to aim for. If a peer supports only TLS 1.3, there is nothing to downgrade to.

### 4.4 Transcript Binding

Every capability that affects security appears in the handshake messages, and the transcript hash enters the key schedule and the Finished MAC. This is the general defense described in [[Protocol-Design-Principles]]. Even if an attacker modifies an unauthenticated early message, the modification changes the keys and the final checks fail.

---

## 5. Downgrade Attack Workflow

The following diagram shows a typical attack and where it is detected.

```mermaid
sequenceDiagram
    participant C as "Client"
    participant A as "Attacker"
    participant S as "Server"
    C->>A: "ClientHello offers TLS 1.3 and TLS 1.2"
    A->>S: "Modified ClientHello offers TLS 1.2 only"
    S->>A: "ServerHello TLS 1.2 with DOWNGRD sentinel"
    A->>C: "ServerHello with sentinel removed"
    C->>S: "ClientKeyExchange and Finished"
    S->>C: "Finished over original transcript"
    Note over C,S: "Transcripts differ so Finished verification fails"
```

The sentinel provides an earlier detection point if the attacker fails to remove it. The Finished exchange provides the deeper, general protection. Both are needed because the sentinel covers a specific version signal while the transcript covers everything.

---

## 6. Real Examples

- POODLE attacked SSL 3.0 by exploiting weak CBC padding. Attackers forced a downgrade from TLS to SSL 3.0 because some clients retried on handshake failure. SSL 3.0 is prohibited by RFC 7568.
- FREAK forced export-grade RSA keys by modifying the cipher suite list. Affected implementations accepted the weak key.
- Logjam forced export-grade 1024-bit Diffie-Hellman. Precomputation for common groups made the attack practical.
- DROWN used an SSLv2-capable server to attack a TLS server sharing the same private key.
- Compression-based attacks such as CRIME relied on a feature that TLS 1.3 removed entirely.

Each incident reinforced the same design direction: remove legacy options, authenticate negotiation, and make fallback visible.

---

## 7. Defense Checklist

A protocol designer can reduce downgrade risk by following these rules.

- Do not send weak options at all if they are never acceptable.
- Put the full list of offered options in the authenticated transcript.
- Make version negotiation explicit rather than overloading a legacy field.
- Signal fallback attempts in a value that is authenticated later.
- Fail closed when a peer selects something unexpected.
- Avoid silent retries at lower versions in clients.
- Keep the number of security-relevant options small.

An application can add its own defenses. HTTP Strict Transport Security tells browsers to use only HTTPS, addressing downgrade at the application layer. RFC 9325 calls this strict TLS and recommends it for protocols that support both plaintext and TLS upgrades.

---

## 8. Detecting Downgrade in Practice

A local lab can make the mechanism visible.

```bash
# Ask a local server for TLS 1.3 only.
openssl s_client -connect localhost:8443 -tls1_3

# Ask for TLS 1.2 only.
openssl s_client -connect localhost:8443 -tls1_2

# Print negotiated version and cipher from a Python client.
python -c "import ssl,socket; c=ssl.create_default_context().wrap_socket(socket.create_connection(('localhost',8443)),server_hostname='localhost'); print(c.version(), c.cipher())"
```

Objective: compare the negotiated version and cipher under different client policies. Dependencies: OpenSSL 3.x and Python 3.11. Replace `localhost:8443` with a locally configured test server using a lab certificate. Expected output: the negotiated protocol matches the requested flag when the server supports it. `-tls1_3` and `-tls1_2` are illustrative flags; verify with `openssl s_client -help` on the installed build. Not executed here.

To see the sentinel in a packet capture, configure a TLS 1.3-capable server to accept TLS 1.2, connect with a TLS 1.2-only client, and inspect the last eight bytes of ServerHello.random in Wireshark. This is an authorized lab exercise.

---

## 9. Summary

Downgrade attacks manipulate unauthenticated negotiation so that peers select weak parameters. TLS 1.3 counters them with explicit version negotiation, authenticated transcripts, fixed DOWNGRD sentinels in ServerHello.random, and the removal of legacy algorithms. The deeper lesson is general: any security-relevant negotiation choice must be covered by the final authenticated transcript.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 7507: TLS Fallback Signaling Cipher Suite Value for Preventing Protocol Downgrade Attacks](https://www.rfc-editor.org/rfc/rfc7507) — IETF, 2015. Accessed 2026-11-24.
- [RFC 7568: Deprecating Secure Sockets Layer Version 3.0](https://www.rfc-editor.org/rfc/rfc7568) — IETF, 2015. Accessed 2026-11-24.
- [RFC 8996: Deprecating TLS 1.0 and TLS 1.1](https://www.rfc-editor.org/rfc/rfc8996) — IETF, 2021. Accessed 2026-11-24.
- [OpenSSL s_client documentation](https://docs.openssl.org/master/man1/openssl-s_client/) — OpenSSL Project, current. Accessed 2026-11-24.
