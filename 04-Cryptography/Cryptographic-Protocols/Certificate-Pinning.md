---
title: Certificate Pinning
aliases:
  - Public Key Pinning
  - HPKP
tags:
  - cryptography
  - protocols
  - tls
  - pki
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Certificate Pinning

> [!info]+ Key idea
>
> Certificate pinning makes a client accept only a specific certificate or public key instead of any certificate from any trusted CA. It reduces the damage of a mis-issued certificate but creates operational risks if the pin is lost or needs to change.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. The Problem Pinning Solves

Ordinary TLS validation trusts every CA in the local trust store for every hostname. If any CA is compromised, misconfigured, or compelled to issue a certificate for a site, an attacker with that certificate and its private key can impersonate the site. Certificate transparency makes mis-issuance visible after the fact, but does not by itself stop a client from accepting the bad certificate.

Pinning adds a second check: the leaf certificate or its public key must match a value the application already knows. Even a valid certificate chaining to a trusted CA is rejected if it is not pinned.

The underlying validation process is described in [[Certificate-Verification]] and [[Public-Key-Infrastructure]].

---

## 2. What to Pin

Several choices exist.

- Pin the exact leaf certificate. This is the strictest but breaks on every certificate renewal.
- Pin the Subject Public Key Info hash, often called an SPKI pin. Reusing the same key across renewals lets the pin remain valid, which is why certificate authorities and browsers preferred this form.
- Pin an intermediate or root CA public key. This narrows trust to one issuer while allowing leaf renewal.
- Pin a certificate transparency log proof rather than a key. This is closer to an audit mechanism than a pin.

A common pin format is the base64-encoded SHA-256 hash of the DER-encoded SPKI. The structure hashed includes the algorithm identifier and the public key, so it is stable across certificate renewals that reuse the key.

$$
\text{pin} = \text{Base64}(\text{SHA-256}(\text{DER}(\text{SubjectPublicKeyInfo})))
$$

---

## 3. HTTP Public Key Pinning and Its Deprecation

HTTP Public Key Pinning, or HPKP, let a web server advertise pins in an HTTP header. Browsers would remember them for a period and refuse connections that did not match.

HPKP was deprecated because of severe operational risks.

- An administrator who lost the private key or misconfigured the pins could lock users out of the site until the pin expired.
- Too few sites deployed it for browsers to justify the complexity.
- Certificate transparency provided a different, less brittle way to detect mis-issuance.

HPKP is no longer a recommended mechanism for general web deployment. The historical lesson is that pinning is powerful but must be managed with care and a backup key. [[SSL-and-TLS-History]] covers the broader pattern of features being removed after operational failures.

---

## 4. Where Pinning Is Still Used

Pinning remains common in situations where the application controls both endpoints or where the trust store is not reliable.

- Mobile applications often pin the API server's public key, because the operating system trust store may include user-installed CAs.
- Desktop applications with a fixed server, such as a corporate client, can pin an internal CA.
- IoT devices with a single service endpoint can pin a key baked into firmware.
- Certificate pinning is used in some secure messaging applications to protect against CA compromise.

These deployments work because the operator controls updates. A browser visiting arbitrary sites cannot safely pin every site it has ever seen.

---

## 5. Trust on First Use

A related mechanism is trust on first use, or TOFU. The client accepts whatever certificate it sees on first connection and stores its key; later connections must match. SSH uses this model, as described in [[SSH]].

TOFU protects against later impersonation if the first connection was honest. It does not protect against an attacker present on the first connection. Pinning with a pre-provisioned value is stronger because there is no vulnerable first use.

---

## 6. Operational Risks

The main risk is availability. If the pinned key is lost, rotated unexpectedly, or replaced by a new CA, every client that has the pin will fail until it is updated. Mitigations include:

- pinning a backup key that is kept offline;
- pinning an intermediate rather than a leaf;
- shipping multiple pins;
- providing an application update path;
- setting a reasonable pin lifetime.

A second risk is privacy. A pin is a long-lived identifier that can be used to track a client across connections. A third risk is that pinning does not replace other validation: a pinned key with an expired or hostname-mismatched certificate should still fail.

---

## 7. Implementing a Pin in Python

```python
import base64
import hashlib
import ssl
from cryptography import x509
from cryptography.hazmat.primitives import serialization

expected_pin = "REPLACE_WITH_BASE64_SHA256_OF_SPKI"

def spki_pin(cert_der: bytes) -> str:
    cert = x509.load_der_x509_certificate(cert_der)
    spki = cert.public_key().public_bytes(
        encoding=serialization.Encoding.DER,
        format=serialization.PublicFormat.SubjectPublicKeyInfo,
    )
    return base64.b64encode(hashlib.sha256(spki).digest()).decode()

ctx = ssl.create_default_context()
with ctx.wrap_socket(socket.create_connection(("localhost", 8443)),
                     server_hostname="localhost") as tls:
    der = tls.getpeercert(binary_form=True)
    assert spki_pin(der) == expected_pin
```

Objective: compute an SPKI pin from a validated certificate and compare it with a stored value. Dependencies: Python 3.11, `cryptography`, and a local lab server. The standard TLS validation still happens in `wrap_socket`; the pin is an additional check. Expected result: the assertion passes only for the expected key. Illustrative code, not executed here.

Common errors: hashing the whole certificate instead of SPKI, using hex where base64 is expected, and forgetting to import `socket`.

---

## 8. Relation to Certificate Transparency

Certificate transparency logs record issued certificates publicly. Monitors can detect certificates issued for a domain without the owner's knowledge. This addresses the same threat as pinning but without requiring each client to store pins.

The two approaches are complementary. Transparency detects mis-issuance; pinning prevents acceptance. Many modern systems use transparency logs plus a restricted trust store or selective pinning for high-value endpoints. [[Certificate-Verification]] mentions how signed certificate timestamps are carried in TLS.

---

## 9. Summary

Pinning restricts trust from "any trusted CA" to a specific key or certificate. It is valuable in controlled deployments and mobile applications, but HPKP showed that browser-scale pinning is operationally dangerous. SPKI pinning survives certificate renewal if the key is reused, and any pinning design needs backup keys, an update path, and continued normal validation.

---

## 10. Worked Example: A Mobile API Pin

A mobile banking application talks to one API domain controlled by the bank. The developers decide to pin the SPKI hash of the API server's public key. During the build, they compute the SHA-256 hash of the DER-encoded SubjectPublicKeyInfo from the current certificate and embed the base64 value in the application.

At runtime the application opens a TLS connection. The operating system validates the chain to its trust store, the application checks the hostname, and then it computes the SPKI pin from the peer certificate and compares it with the embedded value. If an attacker presents a valid certificate from a different CA for the same domain, chain validation succeeds, but the pin comparison fails and the application closes the connection.

Now consider renewal. If the bank reuses the same key pair when it renews the certificate, the pin remains valid and nothing breaks. If the bank generates a new key pair, every installed application rejects the new certificate until it is updated. A robust deployment therefore pins two keys: the current key and a backup key held offline, and it ships application updates well before rotation.

This example shows why pinning works best when the application controls both endpoints and has an update path. A general-purpose browser visiting arbitrary sites cannot know the correct pin in advance.

---

## 11. Security Analysis

Pinning narrows the trust base. Instead of accepting any certificate from any trusted CA, the client accepts one key. This defeats attacks involving a compromised or coerced CA, misissued certificates, and some DNS hijacking scenarios. It does not defeat a compromise of the endpoint holding the pinned private key, nor does it replace hostname or chain validation.

A subtle point is that pinning a leaf key gives no protection during the first connection if the pin is learned from that connection. Trust on first use, used by [[SSH]], has this limitation. A pre-provisioned pin does not.

The operational cost is real. Every key rotation becomes a coordinated deployment event. HPKP failed largely because sites locked themselves out through misconfiguration, and browsers could not safely remember pins for arbitrary sites. RFC 7469 remains useful as a description of the mechanism, but it is not a recommended general web deployment.

Privacy is another consideration. A pin is a stable identifier. A server can use it to recognize a returning client across network changes, and an observer may be able to distinguish application families by which connections fail. Rotate pins as part of the application release cycle and avoid global, long-lived values.

Transparency logs address the same threat differently. They make misissuance visible rather than preventing acceptance. The two mechanisms are complementary, and a high-value deployment can use both.

---

## 12. Troubleshooting and Common Errors

| Symptom | Likely cause | Fix |
|---|---|---|
| Every connection rejected after renewal | Key changed without updating pin | Pin a backup key and ship updates early |
| Pin never matches | Hashed whole certificate instead of SPKI | Hash the DER SubjectPublicKeyInfo |
| Encoding mismatch | Hex and base64 confused | Use one format consistently |
| Pin check passes for wrong host | Normal validation skipped | Keep CERT_REQUIRED and check_hostname enabled |
| Users locked out after misconfiguration | No recovery path | Include a backup pin and an update mechanism |

Compute the pin from a certificate obtained out of band, not from the live connection you are trying to secure. Store pins as configuration rather than hardcoding them where possible, and document the rotation procedure. In a lab, generate a fresh CA and leaf as in [[TLS-Configuration-and-Testing]] and practice the rotation before deploying a pin.

---

## 13. Frequently Asked Questions

Is pinning the same as certificate transparency? No. Transparency logs make misissuance visible after the fact; pinning prevents acceptance at the client. They address the same threat from different directions.

What exactly is hashed in an SPKI pin? The DER encoding of the SubjectPublicKeyInfo structure, which contains the algorithm identifier and the public key. Hashing the whole certificate would change the pin on every renewal.

Does pinning work with certificate renewal? Only if the key is reused. A new key pair produces a new pin and will be rejected until clients are updated. Pin a backup key to make rotation survivable.

Why was HPKP deprecated? Because misconfiguration could lock users out of a site for the lifetime of the pin, and few sites deployed it. The operational risk outweighed the benefit for general web use.

Where is pinning still useful? Mobile apps and controlled deployments where the operator ships updates and knows the exact server key. Service meshes and IoT fleets are common examples.

Does pinning replace hostname validation? No. A pinned key with a certificate for a different hostname must still be rejected. Both checks are required.

Can an attacker bypass a pin? Not without the pinned private key or control of the client's configuration. But a compromised endpoint, a malicious app update, or a user who installs a rogue configuration can defeat it.

What is trust on first use? The client accepts the first certificate it sees and stores its key for later comparison. [[SSH]] uses this model. It is weaker than a pre-provisioned pin because the first connection is unprotected.

---

## 14. Review Questions

1. State the two checks a client performs with pinning enabled. Normal chain and hostname validation, then comparison of the derived pin with the stored value.

2. Why is SPKI pinning more durable than leaf certificate pinning? The public key often survives certificate renewal.

3. Name the main operational risk of pinning. Loss of the pinned key or an unplanned rotation locks out clients.

4. How does certificate transparency complement pinning? It detects misissuance that pinning would block, without requiring each client to store pins.

5. Why should a pin never be learned from the first connection? Because an attacker present on that connection could supply their own key.

---

## 15. Additional Questions

What is a backup pin? A second public key hash shipped with the application, corresponding to a key held offline. If the primary key is lost or rotated, the backup allows continued operation until an update is delivered.

Does pinning protect against a compromised CA? Yes, if the attacker's certificate uses a different public key. It does not protect if the attacker steals the legitimate private key.

Is pinning appropriate for a website? Generally no. HPKP was deprecated because the operational risks were too high for general web deployment. Transparency logs and a well-managed trust store are the mainstream approach.

How do I compute an SPKI pin offline? Load the certificate with a library such as Python cryptography, serialize the public key as DER SubjectPublicKeyInfo, hash it with SHA-256, and encode the result in base64. See the example in this note.

Can a pin be rotated without breaking clients? Only if clients accept both old and new pins during a transition window, or if the pin is delivered through an authenticated update channel.

Does pinning affect performance? The extra hash comparison is negligible. The real cost is operational: key management, documentation, and update coordination.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 7469: Public Key Pinning Extension for HTTP](https://www.rfc-editor.org/rfc/rfc7469) — IETF, 2015. Accessed 2026-11-24.
- [RFC 6962: Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) — IETF, 2013. Accessed 2026-11-24.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-24.
- [Python cryptography X.509 documentation](https://cryptography.io/en/latest/x509/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
