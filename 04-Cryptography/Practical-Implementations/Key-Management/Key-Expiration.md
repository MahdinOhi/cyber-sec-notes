---
title: Key Expiration
aliases:
  - Cryptographic Key Expiration
  - Cryptoperiod Enforcement
tags:
  - cryptography
  - key-management
  - lifecycle
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Key Expiration

> [!info]+ Key idea
>
> Expiration is the planned end of a key's authorised lifetime. It turns a policy decision into an enforceable rule: after a defined date or usage count, the key must stop protecting new data.

## Introduction and purpose

Key expiration is the moment at which a key reaches the end of its cryptoperiod and becomes invalid for its assigned purpose. It is a preventive control, not an incident response. Where [[Key-Revocation]] asks "has this key been compromised?", expiration asks "has this key been in use long enough?".

NIST SP 800-57 Part 1 defines a cryptoperiod as the time span during which a specific key is authorised for use by authorised entities. The standard emphasises that cryptoperiods should be chosen based on the amount of data protected, the strength of the algorithm, the threat environment, and the consequences of compromise. There is no single correct number: a signing key for firmware might last one year, while a session key lasts minutes.

Expiration must be distinguished from deletion. A key can be expired for new encryptions while still being retained for decrypting old data. That retention period is a separate decision, governed by data-retention policy and [[Key-Backup]].

## The complete key lifecycle in context

Expiration is stage 9 in the lifecycle, following retirement from new operations.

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

The diagram shows expiration feeding into both archive and destruction. That branch is the key point: expiration ends one kind of use, not the key's existence.

## How expiration failures defeat strong algorithms

A key that never expires increases risk in three ways. It accumulates ciphertext analysed by an attacker, it increases the quantity of data exposed if it leaks, and it removes the natural forcing function that makes organisations practice rotation.

Failures around expiration are usually enforcement failures:

- The expiry date is recorded in a registry but never checked by the application.
- Certificates expire but clients ignore the error because someone disabled validation to fix an outage.
- A long-lived master key wraps every data key, so expiration of data keys does not reduce exposure of the master.
- The system cannot tell which key encrypted an old record because no version is stored, so expired keys must be kept forever.
- Clock skew between systems causes a key to be accepted after expiry or rejected before replacement is ready.

Again, the cipher is untouched. The control that was supposed to limit exposure simply was not applied.

## How expiration is expressed

Three forms are common. A calendar date is simplest: the key has a `not_after` timestamp. A usage counter limits the number of operations or bytes; AES-GCM has invocation limits in NIST SP 800-38D, and ChaCha20-Poly1305 has a 256 GB per-key-nonce limit described in RFC 8439. A combination of both is strongest.

Certificates encode expiration directly in their validity period, and verifiers are required to check it as part of path validation under RFC 5280. Kerberos tickets carry short lifetimes for the same reason.

When expiration occurs, four things should happen in order: the key is removed from the set of keys used for new operations; a replacement is confirmed as active; the key is retained in a restricted state for decryption or verification only; and after the retention period it is destroyed.

## Practical procedure with code

The example below defines a small key metadata record and enforces both time and usage limits locally.

```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from datetime import datetime, timedelta, timezone
import os

class ExpiringKey:
    def __init__(self, key_id: str, max_ops: int, lifetime_days: int):
        self.key_id = key_id
        self.raw = AESGCM.generate_key(bit_length=256)
        self.created = datetime.now(timezone.utc)
        self.expires = self.created + timedelta(days=lifetime_days)
        self.max_ops = max_ops
        self.ops = 0

    def usable_for_new_data(self) -> bool:
        now = datetime.now(timezone.utc)
        return now < self.expires and self.ops < self.max_ops

    def encrypt(self, plaintext: bytes) -> bytes:
        if not self.usable_for_new_data():
            raise RuntimeError("key expired for new encryptions: " + self.key_id)
        nonce = os.urandom(12)
        self.ops += 1
        return nonce + AESGCM(self.raw).encrypt(nonce, plaintext, None)

k = ExpiringKey("lab-key-003", max_ops=3, lifetime_days=30)
print("initially usable:", k.usable_for_new_data())
for i in range(3):
    k.encrypt(("record " + str(i)).encode())
print("operations used:", k.ops)
print("after limit, usable:", k.usable_for_new_data())
try:
    k.encrypt(b"one more")
except RuntimeError as exc:
    print("rejected as expected:", exc)
```

The lab key has a deliberately tiny operation limit of three so the behaviour is visible immediately. A production limit would be derived from the algorithm's usage bounds and the expected traffic volume. The `encrypt` method checks the policy before doing any cryptographic work, which is the correct enforcement point.

Decryption of old data deliberately does not check the usage counter:

```python
def decrypt_with_key(k: ExpiringKey, blob: bytes) -> bytes:
    nonce, ct = blob[:12], blob[12:]
    return AESGCM(k.raw).decrypt(nonce, ct, None)
```

This separation reflects the lifecycle: expired keys stop encrypting but continue decrypting for as long as retention policy requires.

## Verification

Verify that the key is usable before the limit, rejected after the limit, and still able to decrypt previously produced ciphertext. Also print the expiry timestamp and confirm it matches the configured lifetime. Negative tests of this form are covered in [[Negative-Tests]].

## Security analysis

Set cryptoperiods from risk, not habit. Shorter periods reduce exposure but increase operational complexity and the chance of a rotation mistake. A useful principle is that the key change should happen well before any algorithm usage bound is approached.

Clock accuracy matters. Use UTC and synchronise time with a reliable source, because a system clock jumped forward can expire keys prematurely and a clock jumped backward can extend their life. Include the expiry time in the key metadata record created at generation, and monitor the inventory for keys approaching expiry.

## Common errors and troubleshooting

- A key expires but old data cannot be decrypted because the key was destroyed too early. Keep expired keys for the retention period.
- Systems disagree about validity because of clock skew. Synchronise time and allow a small, documented grace interval only where necessary.
- The expiry check exists in a management tool but not in the application. Enforcement must be on the data path.
- A usage counter is incremented on failed operations, causing early expiry. Count only successful cryptographic operations, or follow the standard's exact counting rule.

## Summary

Expiration ends a key's ability to protect new data at a planned point in time or after a planned number of uses. It is a preventive exposure limit, distinct from revocation and from destruction. The essential pieces are a recorded deadline or counter, enforcement at every point of use, continued availability for old data, and a monitored inventory that makes expiry impossible to miss.

## References

- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management, Part 1: General](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, May 2020. Accessed 2026-11-24.
- [NIST SP 800-38D: Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode and GMAC](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-38D.pdf) — National Institute of Standards and Technology, November 2007. Accessed 2026-11-24.
- [RFC 8439: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc8439) — IETF, 2018. Accessed 2026-11-24.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-24.
- [Python datetime documentation](https://docs.python.org/3/library/datetime.html) — Python Software Foundation, current. Accessed 2026-11-24.
