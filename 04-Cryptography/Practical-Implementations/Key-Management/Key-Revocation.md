---
title: Key Revocation
aliases:
  - Cryptographic Key Revocation
  - Emergency Key Invalidation
tags:
  - cryptography
  - key-management
  - incident-response
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Key Revocation

> [!info]+ Key idea
>
> Revocation is the emergency stop of key management. It declares that a key must no longer be trusted immediately, because it may have been stolen, misused, or superseded for security reasons.

## Introduction and purpose

Key revocation is the process of invalidating a key before its scheduled end of life. It differs from [[Key-Expiration]], which is the natural, planned end of a key's validity, and from [[Key-Rotation]], which is an orderly scheduled replacement. Revocation is reactive: it answers an incident.

The classic example is a private key that has been exposed. Until the revocation is published and honoured, an attacker can sign messages or decrypt traffic that everyone else believes came from the legitimate owner. Revocation shrinks that window.

Revocation is also a hard distribution problem. The entity that revokes a key must inform every party that might rely on it, and every party must check the revocation status before trusting the key. If either side fails, the revocation has no effect. This is why certificate revocation lists, OCSP, and CRLite-style mechanisms exist in public-key infrastructure.

## The complete key lifecycle in context

Revocation is stage 11 in the lifecycle, reached from the active-use state when an incident occurs.

```mermaid
flowchart TD
    A["1 Plan and policy: algorithm, key size, lifetime"] --> B["2 Generate: unpredictable random keying material"]
    B --> C["3 Register and label: owner, purpose, ID, dates"]
    C --> D["4 Distribute and install: secure channel to authorised entity"]
    D --> E["5 Store and protect: secrets inside a trust boundary"]
    E --> F["6 Use: encrypt, decrypt, sign, verify, derive"]
    F --> G{"7 Rotate: replace at end of crypto period"}
    G -->|"still valid"| F
    G -->|"new key active"| H["8 Retire old key from new operations"]
    H --> I["9 Expire: reach end of lifetime"]
    I --> J["10 Archive or escrow: recovery of old data only"]
    I --> K["11 Revoke: emergency invalidation"]
    K --> L["12 Destroy: cryptographically erase all copies"]
    J --> L
    L --> A
```

The arrow from revocation to destruction is deliberate. After a key is revoked, the only safe long-term outcome is to remove every usable copy. The revoked key may still be needed briefly to decrypt old data during migration, but it must never again be accepted for new operations.

## How revocation failures defeat strong algorithms

Revocation does not strengthen the algorithm at all; it limits the consequences of a key compromise. If revocation fails, the attacker keeps a valid credential. Failure modes include:

- A revocation that is recorded locally but never propagated to verifiers.
- Verifiers that cache a "valid" result for too long, so a revoked certificate keeps working.
- Applications that do not check revocation status at all, or that treat a network failure as "valid" (fail-open behaviour).
- A compromise discovered late, so the attacker had months of undetected use.
- No mechanism to revoke a specific symmetric key, because the system has no key identifiers in its data format.

In each case the mathematics is irrelevant: the system trusts a key that should not be trusted.

## Revocation mechanisms

Certificates are the best-known case. A certificate authority can publish a certificate revocation list (CRL), a signed list of serial numbers that are no longer valid. The Online Certificate Status Protocol (OCSP) lets a verifier ask about one certificate; OCSP stapling lets the server deliver a signed, recent status response. RFC 5280 defines the X.509 certificate and CRL model.

Symmetric systems need their own approach because there is no public directory. Common methods are a local key-status table containing state values such as active, retired, revoked, and destroyed; a signed revocation announcement distributed to all nodes; and short-lived keys that expire so quickly that explicit revocation is unnecessary. Short-lived certificates, popular in service meshes, implement the last idea.

Cryptographic accumulators and transparency logs are more advanced approaches that allow compact proofs of non-revocation. They are useful at very large scale but add complexity.

The state machine for a key is simple but must be enforced everywhere:

```mermaid
stateDiagram-v2
    [*] --> Generated
    Generated --> Active: install and enable
    Active --> Retired: scheduled rotation
    Active --> Revoked: suspected compromise
    Retired --> Destroyed: all data migrated
    Revoked --> Destroyed: incident closed
    Retired --> Archived: recovery required
    Archived --> Destroyed: retention ended
```

## Practical procedure with code

The example below implements a local key-status table with a signed revocation record. It uses only local laboratory keys and data.

```python
from cryptography.hazmat.primitives import hashes, hmac
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
import os, struct

# A lab signing key used only to authenticate revocation announcements.
announcement_key = AESGCM.generate_key(bit_length=256)

lab_keys = {
    "lab-key-001": AESGCM.generate_key(bit_length=256),
    "lab-key-002": AESGCM.generate_key(bit_length=256),
}
key_status = {
    "lab-key-001": "active",
    "lab-key-002": "active",
}

def make_announcement(key_id: str) -> bytes:
    body = ("REVOKE:" + key_id).encode()
    mac = hmac.HMAC(announcement_key, hashes.SHA256())
    mac.update(body)
    return body + b"|" + mac.finalize()

def apply_announcement(blob: bytes) -> None:
    body, tag = blob.split(b"|", 1)
    mac = hmac.HMAC(announcement_key, hashes.SHA256())
    mac.update(body)
    mac.verify(tag)
    key_id = body.decode().split(":", 1)[1]
    key_status[key_id] = "revoked"
    print("revoked:", key_id)

ann = make_announcement("lab-key-002")
apply_announcement(ann)
print("status map:", key_status)
```

The HMAC ([[HMAC]]) authenticates the announcement so an attacker cannot revoke arbitrary keys by forging a message. A real system would also include a timestamp and a sequence number to prevent replay of an old announcement, and would use a public signature so every verifier can validate it without sharing a secret.

Enforcement at the point of use is what makes revocation real:

```python
def encrypt_with_key(key_id: str, plaintext: bytes) -> bytes:
    if key_status.get(key_id) != "active":
        raise PermissionError("key is not active: " + key_id)
    nonce = os.urandom(12)
    return struct.pack(">I", int(key_id.split("-")[-1])) + nonce + \
        AESGCM(lab_keys[key_id]).encrypt(nonce, plaintext, None)
```

A check that is not on every critical path is a check that can be bypassed.

## Verification

Three tests confirm revocation works. First, after applying the announcement, `encrypt_with_key` for the revoked identifier raises `PermissionError`. Second, an announcement with a modified body fails HMAC verification. Third, a fresh key identifier remains active and usable. These are negative tests in the sense of [[Negative-Tests]]: the expected outcome is an error.

## Security analysis

Revocation is only as good as its freshness and its reach. Define a maximum acceptable revocation latency in policy, and make sure every component can meet it. Where a status lookup is impossible, prefer short-lived keys so exposure expires naturally.

Important controls include fail-closed behaviour when status cannot be checked, signed and sequenced revocation announcements, a complete inventory of key identifiers, and logging of every revocation and every rejected use. After revocation, plan destruction of the key material once forensic needs are satisfied.

## Common errors and troubleshooting

- A revoked key still works because one service caches the old status. Reduce cache lifetimes and add an explicit invalidation message.
- Applications continue during a revocation-status outage. Change the default from permissive to restrictive, accepting the availability cost.
- The rev announcement is accepted twice. Add a monotonic sequence number and reject older ones.
- Symmetric keys cannot be revoked selectively because the data format lacks a key identifier. Add a version field at design time.

## Summary

Revocation is the emergency invalidation of a key before its planned end. It does not make cryptography stronger; it limits the time an attacker can abuse a compromised key. Effective revocation requires authenticated announcements, rapid propagation, freshness checks, and enforcement at every point of use. Without those, a revocation is only a database entry that nobody reads.

## References

- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management, Part 1: General](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, May 2020. Accessed 2026-11-24.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-24.
- [RFC 6960: X.509 Internet Public Key Infrastructure Online Certificate Status Protocol (OCSP)](https://www.rfc-editor.org/rfc/rfc6960) — IETF, 2013. Accessed 2026-11-24.
- [RFC 6066: Transport Layer Security Extensions, including OCSP stapling](https://www.rfc-editor.org/rfc/rfc6066) — IETF, 2011. Accessed 2026-11-24.
- [Python cryptography HMAC documentation](https://cryptography.io/en/latest/hazmat/primitives/mac/hmac/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
