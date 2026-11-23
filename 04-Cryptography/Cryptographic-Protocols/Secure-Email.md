---
title: Secure Email
aliases:
  - Email Security Cryptography
  - Secure Electronic Mail
tags:
  - cryptography
  - protocol
  - email
  - end-to-end-encryption
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Secure Email

> [!info]+ Key idea
>
> Email security has two distinct layers. Transport and domain-authentication mechanisms such as STARTTLS, SPF, DKIM, and DMARC protect the path and the sending domain, while S/MIME and OpenPGP protect the message itself from the sender's client to the recipient's client. Only the second layer is true end-to-end encryption.

## Purpose and scope

Email was designed in an era when networks were assumed cooperative. A message travels through a chain of mail transfer agents, each of which can read and modify it. Securing email therefore requires answering two different questions. The first is whether the message arrived from a domain authorised to send it and was not altered in transit between servers. The second is whether the content is readable only by the intended recipient, including when intermediate servers are malicious or compromised.

This note provides the cryptographic overview and the comparison between the two end-to-end standards. The detailed packet formats belong in [[S-MIME]] and [[OpenPGP]]. Mail-server hardening, filtering, and anti-spam operations belong in `03-Network-Security/` and `02-System-Security/`. Webmail handling belongs in `07-Web-Security/`.

## Architecture, participants, and threat model

The participants are the sender's mail user agent, the submission agent, one or more mail transfer agents, the recipient's delivery agent, and the recipient's mail user agent. Messages are defined by RFC 5322 and carried as MIME structures defined by the RFC 2045 series, which allows text, attachments, and multipart container types.

Three adversary classes matter. A passive network observer can read traffic on links that are not TLS-protected. An active network attacker can modify messages between hops. A malicious or compromised mail server can read and alter content at rest. Transport security stops the first two only if every hop is protected and certificate checks are enforced. It does not stop the third, because each server terminates TLS and sees plaintext.

```mermaid
flowchart LR
    A["Sender client signs and optionally encrypts"] --> B["Submission agent"]
    B --> C["Relaying MTAs with opportunistic TLS"]
    C --> D["Recipient delivery agent"]
    D --> E["Recipient client verifies and decrypts"]
    C --> F["SPF, DKIM and DMARC checked at receiving boundary"]
```

The diagram shows why domain authentication and end-to-end protection are complementary. SPF, DKIM, and DMARC are evaluated at the boundary; S/MIME and OpenPGP travel with the message and are evaluated by the recipient's client.

## Transport-layer protection and domain authentication

STARTTLS, specified in RFC 3207, upgrades a cleartext SMTP connection to TLS. Because the upgrade is opportunistic by default, an attacker can strip the STARTTLS command and force a cleartext session. MTA-STS, defined in RFC 8461, publishes a policy in DNS and over HTTPS telling senders that TLS is required for a domain, which defeats stripping. DANE for SMTP, defined in RFC 7672, uses DNSSEC to publish a TLS certificate or public-key hash in a TLSA record so that the sender can authenticate the receiving server without relying solely on a public CA. Both depend on the DNSSEC material described in [[DNSSEC]].

SPF, in RFC 7208, publishes a DNS TXT record listing hosts allowed to send for a domain. The receiving server checks the connecting IP against that list. DKIM, in RFC 6376, adds a digital signature over selected headers and the body. The signing domain publishes its public key in DNS, so a receiver can verify that the message was signed by the domain and that the signed parts were not changed. DKIM signatures include an optional expiration time, which limits replay.

DMARC, in RFC 7489, ties the two together. It requires that either the SPF-authenticated sender or the DKIM signing domain align with the domain in the From header, and it tells receivers what to do with failures. A policy of `p=reject` gives the strongest protection against domain spoofing. DMARC does not authenticate the content of the message and does not encrypt it.

## Cryptographic primitives across the layers

Each layer uses different primitives. STARTTLS relies on TLS with ephemeral Diffie-Hellman, X.509 certificates, and AEAD record encryption. DKIM uses a domain private key to sign a hash of selected headers and the message body; RSA with SHA-256 and Ed25519 are common choices. SPF uses no cryptography at all; it is a DNS authorisation list and inherits the trust properties of DNS. DMARC uses no new cryptography either; it is a policy and alignment layer.

End-to-end message security uses hybrid encryption. S/MIME uses the Cryptographic Message Syntax from RFC 5652 with RSA or elliptic-curve key transport and AES content encryption. OpenPGP uses a randomly generated session key, public-key encryption of that session key, and symmetric encryption of the message. Both attach a digital signature so the recipient can verify the sender and the content. The detailed primitives are in [[S-MIME]] and [[OpenPGP]].

The mathematical core of hybrid encryption is the same pattern seen in [[Key-Encapsulation]]: generate a random content-encryption key $k$, encrypt the message as $c = \text{AEAD}_k(m)$, and encrypt $k$ under the recipient's public key. The recipient reverses the process. This gives the speed of symmetric encryption with the key-distribution convenience of public-key cryptography.

## Key establishment and trust models

The transport and domain layers use keys published in DNS or in X.509 certificates. DKIM keys live in DNS TXT records and are selected by a selector label in the signature header. MTA-STS policies are fetched over HTTPS and pinned by DNS. DANE keys are protected by DNSSEC.

The end-to-end layers have different trust models. S/MIME uses X.509 certificates issued by certificate authorities, with email addresses bound to keys in certificates. This gives a hierarchical trust model and centralised revocation through CRLs or OCSP, at the cost of depending on CA correctness. OpenPGP uses a decentralised model in which users sign each other's keys, and trust is decided locally. This avoids a central authority but shifts key-verification work to the user.

Neither model automatically proves that a key belongs to a person. A certificate authority that issues a certificate without proper checks, or a key server that accepts a forged key, can cause misdelivery. Out-of-band fingerprint comparison remains the strongest verification method in both systems.

## Authentication, integrity, and replay protection

Authentication happens at three levels. SPF and DKIM authenticate domains. DMARC checks alignment between domains. S/MIME and OpenPGP signatures authenticate individual mailboxes or keys. A message can pass all domain checks and still come from a compromised account, which is why end-to-end signatures matter for sensitive communication.

Integrity of the message body is provided by DKIM for the signed portion and by the end-to-end signature for the whole content. DKIM signatures do not cover everything: fields added by relaying servers, such as Received headers, are usually excluded. That is intentional, because those fields legitimately change during delivery.

Replay protection is weak in email. DKIM signatures may carry an expiration time, and a receiving server can cache signature identifiers to reject duplicates. S/MIME and OpenPGP signatures include a creation time but no challenge or sequence number, so a valid signed message can be replayed later. Message-ID headers help humans and filters spot duplicates but are not cryptographically protected. Email is therefore a poor substrate for protocols that require strict freshness.

## Encryption, security assumptions, and limitations

End-to-end encryption protects content, not metadata. The To, From, Subject, Date, and routing headers generally remain visible, even in an encrypted message, because mail servers need them. An observer can learn who communicated and when, even if they cannot read the body. Subjects are especially revealing and are not encrypted in the standard S/MIME and OpenPGP message formats.

Security assumes that the recipient's private key is protected, that the sender verifies the correct public key, that the client implementation is free of malleability bugs, and that the recipient's device is not compromised. The last assumption dominates in practice: an attacker who controls an endpoint can read plaintext before it is encrypted or after it is decrypted, making the cryptography irrelevant.

The store-and-forward nature of email also weakens forward secrecy. A message encrypted to a long-term public key can be decrypted years later if that private key is stolen. Neither S/MIME nor OpenPGP provides the rapid key rotation and ratcheting described in [[Double-Ratchet-Algorithm]]. For conversations requiring forward secrecy and post-compromise security, a dedicated messaging protocol is a better fit.

## Common attacks and failure modes

The EFAIL family of attacks, disclosed in 2018, exploited malleability in legacy CBC-based S/MIME and OpenPGP messages. An attacker who obtained a ciphertext could modify it so that a vulnerable mail client leaked plaintext when it reported a decryption or signature failure, often through crafted HTML in the message. The lesson is that decryption failures must not create observable side channels and that AEAD modes should be preferred. Implementations were updated, but old clients and legacy ciphers remain a risk.

Downgrade attacks target transport security by stripping STARTTLS, and target content security by stripping or ignoring signatures. A client that silently displays an unsigned message as if it were signed is vulnerable. Key substitution is another classic issue: OpenPGP key IDs are only 64 bits in older versions and can collide, so verification must use the full fingerprint.

DMARC bypass through lookalike domains, Unicode homographs, and compromised legitimate accounts is common and is not a cryptographic failure. SPF misconfiguration with too many DNS lookups causes temporary failures. DKIM keys shorter than 1024 bits are vulnerable to factoring. Misleading authentication results in a mail client's user interface can cause users to trust a message that failed validation.

## Defensive configuration and practical implementation

A sensible defensive posture combines all layers. Enforce TLS on submission and between your own servers, publish MTA-STS and DNSSEC-backed DANE records where possible, publish SPF and DKIM, move DMARC toward `p=reject`, and use S/MIME or OpenPGP for messages whose content needs end-to-end protection. Clients should disable automatic remote image loading and prefer plain-text display for unexpected messages.

The following OpenSSL commands illustrate signing and verifying an S/MIME message in a lab. They use a local test certificate and must not be treated as a production key-management procedure:

```bash
openssl smime -sign -in message.txt -text -out signed.eml \
  -signer user-cert.pem -inkey user-key.pem
openssl smime -verify -in signed.eml -CAfile ca-cert.pem -out verified.txt
```

```bash
gpg --armor --encrypt --recipient alice@example.com -m message.txt > message.asc
gpg --verify message.sig message.txt
```

The first pair exercises CMS signing and verification; the second exercises OpenPGP encryption and detached-signature verification. In both cases the meaningful output is the verification result, not the ciphertext format.

## DKIM signatures and alignment in detail

A DKIM signature header lists the signed header fields in the `h=` tag, the signing domain in `d=`, the selector in `s=`, the algorithm in `a=`, and the body hash in `bh=`. The body is canonicalised, hashed, and compared with `bh`. Selected headers are canonicalised and hashed, then combined with the body hash and the signature header itself, with the signature value blanked, to form the input to the signing algorithm. The verifier retrieves the public key from DNS at `selector._domainkey.domain` and checks the signature.

Canonicalisation matters because mail servers routinely change whitespace and line endings. Two canonicalisation modes, simple and relaxed, are defined. Relaxed mode tolerates more harmless rewriting, which improves delivery rates but gives an attacker slightly more freedom to modify a message without breaking the signature. A signer choosing relaxed mode accepts that some header changes will not invalidate the signature.

DKIM alone does not say whether the signing domain is the domain the user sees in the From header. DMARC alignment supplies that link. In relaxed alignment, a subdomain of the From domain is acceptable; in strict alignment, the domains must match exactly. A DKIM signature from `mail.example.com` passes relaxed alignment for `example.com` but fails strict alignment. Organisations with many sending subdomains must choose deliberately.

The `x=` tag on a DKIM signature gives an expiration time. A verifier receiving a message after that time should treat the signature as expired. This limits how long a captured signed message can be reused to pass authentication, although it does not prevent replay inside the validity window.

## EFAIL in depth and the lesson for implementers

The EFAIL attacks exploited two related behaviours in legacy OpenPGP and S/MIME cipher modes. In CBC mode, an attacker who knows part of the plaintext can craft a modified ciphertext that causes a specific plaintext fragment to appear at a chosen position, because decryption is malleable before the integrity check rejects it. If a mail client renders a decryption failure together with attacker-controlled HTML, the crafted plaintext can be turned into an image URL or form action that exfiltrates the recovered data to the attacker.

The second variant abused a signature-verification path. Some clients would report the original signed plaintext alongside a modified ciphertext in a way that leaked the difference. Both variants required the attacker to have obtained a copy of the original ciphertext, which makes them targeted attacks rather than mass exploitation.

The robust fixes are architectural. AEAD modes reject modified ciphertext before any plaintext is exposed. Clients should stop rendering HTML in messages that failed signature or decryption verification, should not include recovered plaintext in error reports, and should treat any cryptographic failure as a terminal condition for that message. The incident is a useful illustration of a general rule from [[Authenticated-Encryption]]: unauthenticated plaintext must never be acted upon, even briefly.

## Key management in mail clients

The strongest email cryptography still fails if keys are poorly managed on the client. A signing key that is unlocked for the whole session allows malware to sign at will. An encryption key stored without a passphrase means that a stolen laptop exposes every archived message. A key whose fingerprint was never checked offers no protection against substitution.

Good client design keeps signing keys locked except during an explicit signing operation, uses a passphrase-protected private key with a memory-hard derivation function where the format allows it, and displays full fingerprints in a way users can actually compare. GnuPG's modern default key protection and S/MIME certificates on hardware tokens both follow this principle. Automatic key discovery is convenient but must never be treated as automatic key trust.

Archived encrypted mail deserves special thought. Because neither S/MIME nor OpenPGP provides forward secrecy, a single key compromise can expose years of messages. Some users mitigate this by using separate encryption subkeys or certificates for different periods and destroying the old private keys after the retention period ends. That reduces exposure but also means older mail can no longer be decrypted, so the policy must be deliberate.

## Comparing the two end-to-end standards

The choice between S/MIME and OpenPGP is usually driven by the surrounding infrastructure rather than by the cryptographic primitives, which are similar when both use modern algorithms. S/MIME fits organisations that already operate a PKI, need centralised issuance and revocation, and want tight integration with mail clients. OpenPGP fits users who want decentralised trust, offline key generation, and no dependency on a certificate authority.

| Property | S/MIME | OpenPGP |
|---|---|---|
| Trust model | Hierarchical X.509 PKI | Decentralised web of trust |
| Key distribution | Certificates from CA or directory | Keyservers, directories, direct exchange |
| Typical content cipher | AES-GCM | AES-GCM, OCB, or ChaCha20 |
| Revocation | CRL and OCSP, if checked | Revocation certificates, often slow to propagate |
| Forward secrecy | No | No |
| Current core standard | RFC 8551 and RFC 8550 | RFC 9580 |

Neither format protects the Subject line by default, neither provides forward secrecy, and neither enforces freshness. Applications requiring those properties should use a dedicated messaging protocol instead.

## Relationship to the rest of the vault

The two end-to-end standards are documented separately in [[S-MIME]] and [[OpenPGP]]. The generic properties of end-to-end encryption are discussed in [[End-to-End-Encryption]]. Domain authentication and mail-server hardening belong in `03-Network-Security/`. Signature and hybrid-encryption primitives are in [[Digital-Signatures]] and [[Key-Encapsulation]]. DNS-based key publication relies on [[DNSSEC]].

## References

- [RFC 5322: Internet Message Format](https://www.rfc-editor.org/rfc/rfc5322) — IETF, 2008. Accessed 2026-11-24.
- [RFC 3207: SMTP Service Extension for Secure SMTP over Transport Layer Security](https://www.rfc-editor.org/rfc/rfc3207) — IETF, 2002. Accessed 2026-11-24.
- [RFC 6376: DomainKeys Identified Mail (DKIM) Signatures](https://www.rfc-editor.org/rfc/rfc6376) — IETF, 2011. Accessed 2026-11-24.
- [RFC 7208: Sender Policy Framework (SPF) for Authorizing Use of Domains in Email](https://www.rfc-editor.org/rfc/rfc7208) — IETF, 2014. Accessed 2026-11-24.
- [RFC 7489: Domain-based Message Authentication, Reporting, and Conformance (DMARC)](https://www.rfc-editor.org/rfc/rfc7489) — IETF, 2015. Accessed 2026-11-24.
- [RFC 8461: SMTP MTA Strict Transport Security (MTA-STS)](https://www.rfc-editor.org/rfc/rfc8461) — IETF, 2018. Accessed 2026-11-24.
- [RFC 7672: SMTP Security via Opportunistic DNS-Based Authentication of Named Entities (DANE) Transport Layer Security](https://www.rfc-editor.org/rfc/rfc7672) — IETF, 2015. Accessed 2026-11-24.
- [RFC 8551: Secure/Multipurpose Internet Mail Extensions (S/MIME) Version 4.0 Message Specification](https://www.rfc-editor.org/rfc/rfc8551) — IETF, 2019. Accessed 2026-11-24.
