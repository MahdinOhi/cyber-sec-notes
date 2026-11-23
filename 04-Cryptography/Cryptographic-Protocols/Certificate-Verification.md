---
title: Certificate Verification
aliases:
  - Certificate Validation
  - CertificateVerify
tags:
  - cryptography
  - protocols
  - tls
  - pki
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Certificate Verification

> [!info]+ Key idea
>
> Two different checks share this name. Chain verification decides whether a certificate is trustworthy and belongs to the intended host. CertificateVerify is the TLS message that uses the verified public key to sign the handshake transcript, proving possession of the corresponding private key.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Two Meanings

In TLS documentation the phrase certificate verification can refer to:

- X.509 path validation, performed by the relying party on the chain received in the Certificate message;
- the CertificateVerify handshake message, which is a signature by the endpoint over the transcript.

Both are required. A valid chain with no proof of private-key possession is useless, and a valid signature with an untrusted certificate is equally useless. This note covers both, starting with chain validation.

---

## 2. X.509 Path Validation

RFC 5280 defines path validation. Given a leaf certificate, a set of intermediate certificates, and a local trust store, the validator builds and checks a path to a trust anchor.

The main steps are:

1. Build a candidate path by matching issuer names to subject names, preferring certificates supplied by the peer.
2. Verify each certificate's signature with the issuer's public key.
3. Check validity dates: the current time must lie within notBefore and notAfter.
4. Check that each intermediate has CA status and that path length constraints are respected.
5. Check name constraints, policy constraints, and critical extensions that the implementation understands.
6. Check revocation status according to local policy.
7. Verify that the leaf certificate's subject alternative names contain the requested hostname.
8. Check that the leaf's key usage and extended key usage permit TLS server or client authentication.

A failure at any step is fatal. The validator must never silently skip a check because a certificate is missing an extension that is optional in some profiles. Critical extensions must be understood and processed; unknown critical extensions require rejection.

```mermaid
flowchart TD
    START["Received certificate chain"] --> BUILD["Build path to trust anchor"]
    BUILD --> SIG["Verify each signature"]
    SIG --> TIME["Check validity dates"]
    TIME --> CONST["Check CA flags and constraints"]
    CONST --> REV["Check revocation policy"]
    REV --> NAME["Match hostname to subjectAltName"]
    NAME --> KEYUSE["Check key usage and EKU"]
    KEYUSE --> RESULT["Accept leaf public key"]
    SIG --> FAIL["Abort with fatal alert"]
    TIME --> FAIL
    CONST --> FAIL
    NAME --> FAIL
    KEYUSE --> FAIL
```

The diagram shows that validation is a conjunction: every check must pass. Implementations sometimes blur these steps, but the security property depends on all of them.

---

## 3. Hostname Matching

A certificate might be perfectly valid yet issued for a different name. Hostname validation must compare the requested name against the subject alternative name extension, not the older common name field. Wildcards are allowed only in the leftmost label and usually match a single label; implementation rules vary, so applications should use a maintained library rather than custom matching.

IPv6 addresses in URLs introduce another edge case. Python's `ssl` module handles hostname matching when `check_hostname = True` and the correct `server_hostname` is passed. A client that sets `verify_mode = ssl.CERT_REQUIRED` but leaves hostname checking off still accepts any valid certificate from any trusted CA.

---

## 4. Trust Stores and Pinning

The trust store is a local set of root certificates. A browser or operating system typically includes many CAs, any of which could issue a certificate for any domain. This is a broad trust assumption.

Certificate pinning restricts acceptance to a specific certificate or public key. HTTP Public Key Pinning was deprecated because of operational risks, but pinning remains common in mobile applications and in some desktop clients. See [[Certificate-Pinning]].

A restricted trust store is often a better enterprise solution: load only the CA that should have issued the service's certificate. The Python `ssl` method `load_verify_locations(cafile=...)` does this. [[TLS-Configuration-and-Testing]] shows a local lab setup.

---

## 5. The CertificateVerify Message

Once the chain is accepted, the client verifies that the server actually holds the leaf private key. In TLS 1.3 the CertificateVerify message contains a signature over:

```text
64 bytes of 0x20
|| context string: "TLS 1.3, server CertificateVerify"
|| 0x00
|| Transcript-Hash(Handshake Context, Certificate)
```

The 64 spaces are a compatibility artifact from TLS 1.2's padded signature input. The context string is a domain separator: a client uses "TLS 1.3, client CertificateVerify" so that a signature from one role cannot be used in the other. The zero byte terminates the context.

The transcript hash covers ClientHello, ServerHello, EncryptedExtensions, CertificateRequest if present, and Certificate. CertificateVerify itself is excluded. Because ClientHello and ServerHello contain the key shares, the signature binds the identity to the ephemeral key exchange.

Formally, if $\sigma$ is the signature, $pk$ the leaf public key, $m$ the structure above, and $H$ the transcript hash:

$$
\text{Verify}(pk, m, \sigma) = \text{true}
$$

A failed verification must produce a fatal decrypt_error alert. An implementation must not fall back to a different algorithm or continue with an unverified peer.

---

## 6. Signature Algorithms

The signature scheme is negotiated with the signature_algorithms extension in ClientHello. TLS 1.3 supports RSASSA-PSS variants, ECDSA with SHA-256, SHA-384, or SHA-512, and EdDSA with ed25519 or ed448. RSA PKCS#1 v1.5 signatures are not allowed for CertificateVerify in TLS 1.3, though they may appear in older certificates.

RSA-PSS is randomized and has a stronger security proof than PKCS#1 v1.5. Its parameters must match exactly: the hash used for the message, the MGF1 hash, and the salt length. RFC 8446 specifies rsa_pss_rsae_sha256 for RSA keys in RSA certificates and rsa_pss_pss_sha256 for keys in PSS-restricted certificates. Confusing these is a common interoperability error.

ECDSA signatures require a fresh, unpredictable nonce per signature. Reusing the ECDSA nonce can reveal the private key. RFC 6979 deterministic ECDSA avoids random nonce failures but introduces fault-attack considerations; RFC 9325 discusses both sides.

---

## 7. Signature Verification With Python

```python
from cryptography import x509
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import padding, utils

# Illustrative: verify an RSA-PSS signature over a prepared message.
public_key = cert.public_key()  # cert is a validated leaf certificate
message = b"64 spaces" + b"TLS 1.3, server CertificateVerify" + b"\x00" + transcript_hash
try:
    public_key.verify(
        signature,
        message,
        padding.PSS(mgf=padding.MGF1(hashes.SHA256()), salt_length=32),
        utils.Prehashed(hashes.SHA256()),
    )
except Exception:
    raise SystemExit("CertificateVerify failed")
```

Objective: show the inputs to a TLS 1.3 CertificateVerify verification. Dependencies: Python 3.11 and `cryptography`. The real 64-space prefix and exact transcript hash must be used; the placeholder string here is not protocol-valid. Expected result: no exception when the signature is correct. Illustrative code, not executed here.

A complete implementation would use `Prehashed` only when it hashed the transcript itself, and would verify ECDSA or EdDSA for the corresponding algorithm identifiers.

---

## 8. Differences From TLS 1.2

In TLS 1.2, the server's signature appeared in ServerKeyExchange and covered the two random values plus the DH parameters. TLS 1.3 moved the signature to CertificateVerify and expanded its input to the entire transcript including the certificate and negotiated extensions.

This change closes several gaps. An attacker can no longer alter the cipher suite list, extensions, or certificate without invalidating the signature. The signature also now proves possession of the key associated with the certificate that was actually sent. In TLS 1.2, the separation between ServerKeyExchange and Certificate allowed some confusion in poorly implemented stacks.

---

## 9. Common Failures

- Checking the chain but skipping hostname validation.
- Accepting a self-signed leaf because the signature over the transcript verifies.
- Verifying CertificateVerify with the intermediate's key instead of the leaf's key.
- Using the wrong context string for client authentication.
- Including CertificateVerify itself in the transcript hash.
- Accepting RSA PKCS#1 v1.5 signatures despite negotiating PSS.
- Ignoring a critical extension that the implementation does not understand.

Historical incidents such as DROWN and ROBOT involved certificate and key handling weaknesses; see [[Common-TLS-Attacks]] and Module 6.

---

## 10. Summary

Certificate verification is two linked operations. Path validation establishes that the leaf public key is trustworthy for the requested name, and CertificateVerify proves that the peer holds the corresponding private key by signing the transcript. TLS 1.3 strengthens both by encrypting the certificate message and by binding the signature to the full handshake through a role-specific context string and transcript hash.

---

## 11. Worked Example: Verifying a Server Signature

A client has received a validated leaf certificate with an RSA public key and negotiated rsa_pss_rsae_sha256. The transcript through Certificate hashes to a 32-byte value $h$. The server's CertificateVerify message contains a signature $\sigma$.

The client constructs the signed message as 64 bytes of 0x20, followed by the ASCII string "TLS 1.3, server CertificateVerify", a single zero byte, and $h$. It verifies $\sigma$ with the leaf public key, using RSASSA-PSS with SHA-256 for both the message and MGF1 and a salt length of 32. If verification succeeds, the client knows the server holds the private key and that the transcript was not altered.

Now suppose an attacker had swapped the client's key share for its own. The transcript hash would be different, so the signature would not verify. Suppose instead the attacker replayed a CertificateVerify from an earlier connection. The earlier transcript hash would not match the current one, so verification fails. Finally, suppose the attacker took a client CertificateVerify and sent it as the server's message. The context string differs, so the signed bytes differ.

Each of these is a concrete instance of transcript binding and role separation described in [[Protocol-Design-Principles]].

---

## 12. Frequently Asked Questions

Why 64 spaces? They are a compatibility artifact from TLS 1.2's padded signature construction. RFC 8446 kept the length so existing implementation patterns still work.

What is the zero byte after the context string? A separator terminating the ASCII context, mirroring the TLS 1.2 structure.

Why does the server sign the transcript rather than just its random? Signing the full transcript binds identity to the negotiated algorithms, key shares, and certificate, preventing substitution.

Is CertificateVerify sent in PSK handshakes? No. A PSK authenticates the handshake implicitly, so no certificate or signature is needed.

Which algorithms are allowed in TLS 1.3? RSASSA-PSS, ECDSA, and EdDSA. Static RSA key transport was removed; RSA is used only for signatures.

What if certificate validation fails? The handshake aborts before CertificateVerify is used. An implementation must not verify the signature with an untrusted key.

Does chain validation include hostname checking? Yes in practice, although the mechanism is separate from RFC 5280 path validation. A valid chain for the wrong name must be rejected.

---

## 13. Review Questions

1. Write the CertificateVerify signed structure. 64 spaces, context string, zero byte, transcript hash.

2. What context string does a client use? "TLS 1.3, client CertificateVerify".

3. Which messages are included in the signed transcript? Everything through Certificate, excluding CertificateVerify itself.

4. Why are RSASSA-PSS parameters significant? A mismatch in hash, MGF1 hash, or salt length causes verification failure.

5. What does a failed signature produce? A fatal decrypt_error alert and connection termination.

---

## 14. Security Analysis and Errors

The most dangerous implementation error is verifying the signature with a key that was not validated. This reduces authentication to self-assertion: an attacker sends its own certificate and signs with the matching private key. Always validate the chain and hostname before using the leaf key.

The second most common error is mismatching the context string or transcript range. A signature over the wrong bytes is a valid signature over the wrong statement, and it will fail at the peer. Debugging requires reconstructing the exact transcript, including message headers. See [[Protocol-Messages]].

Third, ECDSA nonce reuse can leak the signing key. Use a library that generates nonces securely or applies RFC 6979 deterministic signing with awareness of fault attacks, as RFC 9325 discusses.

Common failure symptoms are decrypt_error alerts that appear only with one peer implementation. Check algorithm negotiation first, then transcript construction, then certificate validation order.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 8017: PKCS #1: RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [Python cryptography X.509 documentation](https://cryptography.io/en/latest/x509/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
