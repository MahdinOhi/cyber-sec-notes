---
title: Certificate Pinning Concepts
aliases:
  - TLS Certificate Pinning
  - Public Key Pinning
tags:
  - web-security
  - web-fundamentals
  - pki
  - mobile
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Certificate Pinning Concepts

> [!info]+ Key idea
>
> Certificate pinning tells a client to accept only a specific certificate or public key for a host, even if another certificate chains to a trusted authority. It adds a second check on top of normal validation and is most useful in mobile and high-security applications, but it creates a real operational burden when certificates rotate.

## 1. Introduction and Fundamentals

Normal certificate validation asks whether a certificate chains to a trusted root, is valid at the current time, matches the hostname, and has not been revoked. Trust is therefore distributed across many certificate authorities. Any one of them could, in principle, issue a certificate for your domain, correctly or incorrectly.

Certificate pinning narrows that trust. The client stores a copy of the expected certificate or a fingerprint of its public key and refuses any connection where the presented certificate does not match. This means that even a mistakenly issued certificate from a trusted authority is rejected.

Pins are usually fingerprints rather than full certificates. A fingerprint is a short value produced by hashing the certificate or its public key. The SHA-256 hash function is commonly used. A public key pin is more durable than a full certificate pin because the public key often stays the same when a certificate is renewed.

Key terms include pin (the stored expected value), fingerprint (a hash used as a pin), leaf pin (a pin on the end-entity certificate), CA pin (a pin on an intermediate or root), backup pin (a second pin held in reserve for rotation), and pinning (the practice of enforcing pins).

## 2. How Pinning Works

The client performs normal TLS validation first. After the handshake, or during a validation callback, it compares the presented certificate or public key against the stored pin. If the values match, the connection proceeds. If not, the connection fails even though the chain was valid.

The following diagram shows the two checks.

```mermaid
flowchart TD
  A["TLS connection attempt"] --> B["Normal chain and hostname validation"]
  B --> C{"Chain valid?"}
  C -->|"No"| D["Reject connection"]
  C -->|"Yes"| E["Compute fingerprint of peer key"]
  E --> F{"Fingerprint matches a stored pin?"}
  F -->|"No"| D
  F -->|"Yes"| G["Accept connection"]
```

In the diagram, validation and pinning are separate gates. A certificate must pass both. This is why pinning is described as defense in depth: it does not replace validation, it adds to it.

### 2.1 Leaf versus CA Pinning

A leaf pin checks the exact end-entity certificate or its public key. It is precise but brittle, because renewing the certificate changes it. A CA pin checks an intermediate or root public key. It survives leaf renewal but trusts every certificate issued by that CA, which weakens the benefit. Many designs pin an intermediate as a compromise.

### 2.2 Static and Dynamic Pinning

Static pins are compiled into the application. They are reliable but require an application update to change. Dynamic pinning learns pins on first use, a model called trust on first use, abbreviated TOFU. TOFU protects against later impersonation but not against an attacker present at the first connection.

## 3. Security Analysis

### 3.1 Threats Addressed

Pinning addresses misissued certificates, compromised certificate authorities, and attackers who trick a user into installing a malicious root. These are precisely the cases where normal validation will not help. Pinning is therefore valuable for mobile banking, messaging applications, and critical infrastructure clients.

### 3.2 Limitations and Risks

The biggest risk is availability. If the pin does not match the new certificate after a renewal, the application stops working until it is updated. This has caused real outages. A backup pin reduces the risk but weakens security slightly because more keys are trusted.

Pinning does not protect against a compromised server. If the server itself is malicious, it presents a pinned certificate and the connection is still secure in the TLS sense but leads to the wrong application behavior. Pinning also does not replace Certificate Transparency monitoring.

### 3.3 Detection and Operational Practice

Organizations monitor pin failures in telemetry. A sudden spike indicates a certificate rotation that was not accompanied by a pin update, or a possible attack. Rollouts use staged deployment and long lead times. Backup pins are generated and stored securely before they are needed.

## 4. Practical Implementation

### 4.1 Computing a Public Key Pin

The following safe command computes a SHA-256 fingerprint of the public key in a certificate. It does not contact any network.

```bash
openssl x509 -in /lab/leaf.pem -pubkey -noout | openssl pkey -pubin -outform DER | openssl dgst -sha256 -binary | base64
```

Purpose: derive the base64-encoded SHA-256 hash of the Subject Public Key Info structure, which is the value used in HTTP Public Key Pinning style configurations. The `-pubkey` flag extracts the public key. `openssl pkey -pubin -outform DER` converts it to binary DER. `openssl dgst -sha256 -binary` hashes it. `base64` encodes the result. Dependencies: OpenSSL. Expected output is a base64 string. This output is illustrative because it depends on the certificate. Common error: hashing the whole certificate instead of the public key produces a different value. Verification: run the command on a renewed certificate that reuses the same key and confirm the pin is unchanged.

### 4.2 Pinning in a Python Client

The following example compares the fingerprint of the peer certificate with an expected value.

```python
import hashlib
import socket
import ssl

EXPECTED = "a1b2c3d4"  # illustrative truncated SHA-256 fingerprint

context = ssl.create_default_context()
with socket.create_connection(("localhost", 8443)) as sock:
    with context.wrap_socket(sock, server_hostname="localhost") as tls:
        der = tls.getpeercert(binary_form=True)
        actual = hashlib.sha256(der).hexdigest()
        if actual != EXPECTED:
            raise RuntimeError("pin mismatch")
```

Purpose: enforce a certificate pin after a normal validated handshake. `create_default_context` keeps chain and hostname checks active. `getpeercert(binary_form=True)` returns the DER certificate. `hashlib.sha256` produces the fingerprint. The comparison aborts on mismatch. Dependencies: Python 3.7 or newer and a lab TLS server. Expected behavior: the connection succeeds only when the pin matches. Security implication: a wrong pin causes a denial of service, so keep a backup pin. Common error: setting `check_hostname` to false while pinning, which removes one layer of defense. Verification: generate two lab certificates and confirm only the pinned one works.

### 4.3 A Vulnerable and Secure Mobile Configuration

Android provides network security configuration for pinning. The vulnerable case has no pin set.

```xml
<network-security-config>
  <base-config cleartextTrafficPermitted="false" />
</network-security-config>
```

The secure case adds a pin set with a backup pin.

```xml
<network-security-config>
  <domain-config>
    <domain includeSubdomains="true">example.com</domain>
    <pin-set expiration="2027-01-01">
      <pin digest="SHA-256">PRIMARY_PIN_BASE64</pin>
      <pin digest="SHA-256">BACKUP_PIN_BASE64</pin>
    </pin-set>
  </domain-config>
</network-security-config>
```

Purpose: show how a mobile app restricts trust to named keys. The `domain` element selects the host. `pin-set` holds the expected hashes. The `expiration` attribute disables pinning after a date to avoid permanent lockout. Dependencies: Android application with network security configuration. Expected behavior: connections to `example.com` fail if neither pin matches. Security implication: store the backup pin safely and rotate deliberately. Common error: pinning only the current leaf with no backup. Verification: use a lab server with a different certificate and confirm rejection.

### 4.4 HTTP Public Key Pinning and Its Status

HTTP Public Key Pinning, abbreviated HPKP, was a header-based pinning mechanism defined in RFC 7469. It was deprecated because misconfiguration could lock users out of a site for the duration of the policy, and attackers could abuse it in some scenarios. Modern browsers have removed support.

```http
Public-Key-Pins: pin-sha256="PRIMARY_PIN"; pin-sha256="BACKUP_PIN"; max-age=5184000
```

Purpose: show the historical header format for context. It is not recommended for new deployments. The secure modern alternative is application-level pinning in mobile clients plus Certificate Transparency monitoring on the web. Verification: check current browser documentation before considering any header-based pinning.

## 5. Advanced Topics

### 5.1 Pinning and Certificate Rotation

Rotation must be planned. Generate the next key pair in advance, compute its pin, and deploy the pin to clients before switching certificates. Keep at least one backup pin active. After rotation, remove the old pin once all clients have updated.

### 5.2 Pinning in Service-to-Service Communication

Internal services often use mutual TLS and a private CA. Pinning can supplement the private CA, but the operational cost is high. Many teams rely on a tightly controlled CA and short-lived certificates instead.

### 5.3 Relationship to Certificate Transparency

Certificate Transparency provides public evidence of misissuance, while pinning enforces a local rule. They address the same threat from different directions. Web browsers have largely favored transparency because it avoids the lockout risk of pinning. Pinning remains common in applications where the developer controls both ends of the connection.

## 6. Common Mistakes and Misconceptions

Pinning the leaf certificate with no backup is a frequent cause of outages.

Believing pinning replaces normal validation is wrong. Both checks are required.

Assuming pinning is a web browser feature is outdated. Header-based pinning was deprecated; application-level pinning is the current approach.

Thinking that a pin guarantees the server is honest is incorrect. It only restricts which certificate is accepted.

## 7. Worked Example and Pin Lifecycle

A pin is only useful if it is generated correctly and maintained over time. This section walks through a complete lab exercise that generates a public key pin, enforces it, and then simulates a certificate rotation.

### 7.1 Generating Pins from a Certificate and Its Key

Two commands produce two different values. Hashing the whole certificate gives a certificate fingerprint, which changes on every renewal. Hashing the Subject Public Key Info gives a public key pin, which stays stable when the certificate is renewed with the same key.

```bash
openssl x509 -in /lab/leaf.pem -pubkey -noout | openssl pkey -pubin -outform DER | openssl dgst -sha256 -binary | base64
```

Purpose: derive the base64 SHA-256 public key pin. The first command extracts the public key in PEM form. The second converts it to binary DER, which is the canonical encoding that pinning tools hash. The third computes the digest, and `base64` encodes it. Dependencies: OpenSSL. Expected output is a base64 string of about 44 characters. This output is illustrative because it depends on the key. Common error: piping the certificate directly into `dgst` produces a certificate fingerprint, not a public key pin. Verification: renew the certificate using the same key and confirm the pin is unchanged.

```bash
openssl x509 -in /lab/leaf.pem -outform DER | openssl dgst -sha256
```

Purpose: compute the whole-certificate fingerprint for comparison. The `-outform DER` flag produces the binary encoding. The digest is printed in hexadecimal. Expected output is a 64-character hex string. This value changes when the certificate is reissued even if the key is unchanged, which is why public key pins are preferred. Verification: compare the two commands' outputs and confirm they differ.

### 7.2 Enforcing Two Pins in a Client

A backup pin allows a controlled rotation. The following Python example accepts either of two fingerprints.

```python
import hashlib
import socket
import ssl

PRIMARY = "a1b2c3d4"
BACKUP = "9e8f7a6b"

context = ssl.create_default_context()
with socket.create_connection(("localhost", 8443)) as sock:
    with context.wrap_socket(sock, server_hostname="localhost") as tls:
        der = tls.getpeercert(binary_form=True)
        actual = hashlib.sha256(der).hexdigest()
        if actual not in (PRIMARY, BACKUP):
            raise RuntimeError("pin mismatch")
```

Purpose: require that the peer certificate fingerprint match one of two expected values. `create_default_context` keeps chain and hostname validation active. `getpeercert(binary_form=True)` returns the DER certificate. `hashlib.sha256` computes the fingerprint. The membership test accepts either pin. Dependencies: Python 3.7 or newer and a lab server. Expected behavior: the connection succeeds only when one pin matches. Security implication: every extra pin widens trust slightly, so keep the set minimal. Common error: storing pins with different hash algorithms and comparing incorrectly. Verification: generate a third certificate and confirm it is rejected.

### 7.3 A Rotation Procedure

Rotation follows a fixed order. First generate the new key pair and compute its pin. Second, deploy the new pin to clients while the old certificate is still in service. Third, confirm that a majority of clients have the new pin. Fourth, switch the server to the new certificate. Fifth, remove the old pin after a defined grace period. Skipping the second step causes immediate failures.

| Pin type | Survives renewal | Trust scope | Operational cost |
|---|---|---|---|
| Leaf certificate | No | One certificate | High |
| Leaf public key | Yes, if key reused | One key | Medium |
| Intermediate public key | Yes | All certificates under that CA | Low |
| Root public key | Yes | Entire CA hierarchy | Lowest |

> [!warning]+ Pinning can lock out every user
>
> A wrong pin or an unplanned rotation makes the application unusable for everyone at once. Always keep a backup pin, test rotations in staging, and define an expiration or recovery path before enabling pins in production.

### 7.4 When Pinning Is the Right Choice

Pinning fits situations where the client is controlled by the same organization as the server, the threat of misissuance is significant, and the organization can manage rotation. Mobile applications and embedded devices fit this profile. Public websites served to arbitrary browsers generally do not, because browser support for header pinning was removed and application update cycles are slow. In those cases Certificate Transparency monitoring and short certificate lifetimes provide most of the benefit with less operational risk.

## 8. Pinning Checklist

Use this list when introducing pinning into an application.

- Generate pins from public keys rather than whole certificates so renewal does not break the client.
- Store at least one backup pin that corresponds to a key held securely offline.
- Test the pin check against a certificate that should fail, not only one that should pass.
- Keep standard chain and hostname validation enabled; pinning is an additional gate.
- Define an expiration date or a recovery path for every pin set.
- Monitor pin failures as a security signal and as an operational signal.
- Confirm that every build of the application carries the same current pins.

> [!important]+ Pinning is a client control
>
> A pin in a browser header is no longer supported. Put pins in applications you control, such as mobile apps, desktop clients, and embedded devices.

## 9. Summary

Certificate pinning adds a local check that the presented certificate or public key matches a stored value. Leaf pins are precise but brittle; CA pins survive renewal but trust more keys. Static pins require application updates, while trust on first use learns pins dynamically. The main risk is operational lockout, managed with backup pins and careful rotation. Modern web browsers favor Certificate Transparency, while mobile and high-security applications still use pinning widely.

## References

- [RFC 7469: Public Key Pinning Extension for HTTP](https://www.rfc-editor.org/rfc/rfc7469) — IETF. 2015. Obsoleted in practice by browser removal. Accessed 2026-11-26.
- [Certificate Pinning](https://owasp.org/www-community/controls/Certificate_and_Public_Key_Pinning) — OWASP. Accessed 2026-11-26.
- [Network security configuration](https://developer.android.com/privacy-and-security/security-config) — Android Developers, Google. Accessed 2026-11-26.
- [Certificate Transparency](https://www.certificate-transparency.org/) — Certificate Transparency Project. Accessed 2026-11-26.
- [OpenSSL x509 documentation](https://docs.openssl.org/master/man1/openssl-x509/) — OpenSSL Project. Accessed 2026-11-26.
