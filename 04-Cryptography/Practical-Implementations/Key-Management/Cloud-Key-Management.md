---
title: Cloud Key Management
aliases:
  - Cloud KMS
  - Managed Encryption Keys
tags:
  - cryptography
  - key-management
  - cloud
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Cloud Key Management

> [!info]+ Key idea
>
> A cloud key management service stores keys in managed hardware and exposes cryptographic operations through an API, so applications use keys without ever receiving the key bytes.

## Introduction and purpose

A cloud key management service (KMS) is a managed service that creates, stores, and uses cryptographic keys under the provider's control. Examples include AWS KMS, Azure Key Vault, Google Cloud Key Management Service, and their hardware-backed variants. The service typically exposes operations such as encrypt, decrypt, sign, verify, and generate data key, guarded by identity-based access policies and recorded in an audit log.

The appeal is operational: the provider handles hardware, redundancy, and much of the rotation workflow. The trade-off is a shared-responsibility model in which the provider protects the hardware and the customer protects the identities and policies that grant access to keys.

This note connects to [[Envelope-Encryption]], which is the usual way applications use a cloud KMS efficiently, and to [[Hardware-Security-Modules]], which describes the underlying hardware class.

## The complete key lifecycle in context

A cloud KMS implements most lifecycle stages as managed operations.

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

Generation happens inside the service, storage is managed, use is an API call, rotation can be automatic, and destruction is a scheduled operation with a waiting period. Distribution to applications is replaced by access policy, which is why identity management becomes the customer's most important control.

## How failures defeat strong algorithms

A cloud KMS does not make AES stronger. It changes where the trust boundary sits. Failures include:

- Over-broad policies where any workload in the account can use any key.
- The application downloading a data key and writing it to disk or logs, defeating the service's boundary.
- No separation between development and production accounts or key rings.
- Automatic rotation enabled without testing whether applications handle multiple key versions.
- Scheduled deletion set to a short window, so an accidental deletion becomes irreversible.
- Ignoring audit logs, so a compromised identity can use keys unnoticed.

In all these cases the cryptographic operations are correct while the access control around them has failed.

## Core concepts

Cloud key hierarchies usually have a root key protected by hardware, below which customer master keys sit, below which data keys are generated for applications. This is envelope encryption in managed form: the application asks the service to generate a data key, receives a plaintext copy briefly for local encryption and a wrapped copy for storage, and later asks the service to unwrap it.

Access control is expressed in policies that bind identities to key operations. A workload identity, such as an IAM role or managed identity, is authenticated by the platform, so no long-lived key credential needs to be stored in the application. This is the main security advantage over environment-variable secrets; see [[Environment-Variables-Secrets]].

Key rotation in a KMS normally creates a new key version while keeping old versions for decryption. Applications must identify which version encrypted a record, usually through metadata in the object header.

Availability depends on the service. Network outages can make encryption impossible, so designs often cache wrapped data keys or use local envelopes to reduce dependence on a live API call.

## Practical procedure with mock operations

Real cloud calls require credentials and a paid account, which are outside a local lab. The example below mimics the sequence with local keys so the workflow is clear and no external service is contacted.

```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.hazmat.primitives.keywrap import aes_key_wrap, aes_key_unwrap
import os

# Simulated KMS master key that never leaves the "service".
KMS_KEY = AESGCM.generate_key(bit_length=256)

def kms_generate_data_key():
    dk = AESGCM.generate_key(bit_length=256)
    return dk, aes_key_wrap(KMS_KEY, dk)

def kms_decrypt(wrapped: bytes) -> bytes:
    return aes_key_unwrap(KMS_KEY, wrapped)

def local_encrypt(plaintext: bytes) -> tuple:
    dk, wrapped = kms_generate_data_key()
    nonce = os.urandom(12)
    ct = AESGCM(dk).encrypt(nonce, plaintext, None)
    return wrapped, nonce, ct

def local_decrypt(record: tuple) -> bytes:
    wrapped, nonce, ct = record
    dk = kms_decrypt(wrapped)
    return AESGCM(dk).decrypt(nonce, ct, None)

record = local_encrypt(b"lab cloud-style record")
print("stored wrapped key bytes:", len(record[0]))
print("round trip:", local_decrypt(record).decode())
```

The application stores only the wrapped key and the ciphertext. The master key stays in the simulated service. In a real deployment, `kms_generate_data_key` and `kms_decrypt` are HTTPS API calls authenticated by workload identity, and every call is logged.

A minimal policy expressed in JSON-like form illustrates the least-privilege idea:

```json
{
  "principal": "lab-workload-role",
  "actions": ["GenerateDataKey", "Decrypt"],
  "resource": "key/lab-app-key",
  "condition": "principal belongs to production account"
}
```

This is illustrative structure, not a vendor-specific policy document. Real policy syntax differs by provider and must be taken from official documentation.

## Verification

Verify that the application never receives the master key, that a workload without the correct identity is denied, that every operation appears in the audit log, and that a rotated key version still decrypts old records. These checks are the cloud equivalent of the local verification steps in [[Key-Wrapping]].

## Security analysis

The provider secures the hardware; the customer secures the identities. That division means identity and access management deserves more attention than key algorithm choice. Use separate keys per application and environment, grant only the operations each workload needs, enable audit logging, and alert on unusual decryption volume.

Be aware of jurisdictional and operational concerns: key material may be stored in a region you did not choose, and service availability becomes part of your availability. Where these matter, a self-managed HSM or an external key store may be appropriate.

## Common errors and troubleshooting

- API calls fail with an access-denied error because the workload identity lacks the action or the key policy lacks the principal. Check both sides; policies must allow in both places on some providers.
- Decryption fails after rotation because the record does not identify the key version. Add version metadata at encryption time.
- An application caches plaintext data keys for too long. Keep the cache short-lived and protected in memory.
- Deletion protection is disabled and a scheduled deletion completes unexpectedly. Enable protection and require dual approval.

## Summary

Cloud key management moves key generation, storage, and operation into a managed hardware service and exposes them through identity-controlled APIs. Its security depends on least-privilege policies, audit logging, envelope encryption, and careful rotation handling. The service protects the key bytes; the customer must protect the identities allowed to use them.

## References

- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management, Part 1: General](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, May 2020. Accessed 2026-11-24.
- [AWS KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) — Amazon Web Services, current. Accessed 2026-11-24.
- [Azure Key Vault documentation](https://learn.microsoft.com/en-us/azure/key-vault/general/overview) — Microsoft, current. Accessed 2026-11-24.
- [Google Cloud Key Management Service documentation](https://cloud.google.com/security-key-management/docs/overview) — Google Cloud, current. Accessed 2026-11-24.
- [FIPS 140-3: Security Requirements for Cryptographic Modules](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.140-3.pdf) — National Institute of Standards and Technology, March 2019. Accessed 2026-11-24.
- [RFC 3394: Advanced Encryption Standard (AES) Key Wrap Algorithm](https://www.rfc-editor.org/rfc/rfc3394) — IETF, 2002. Accessed 2026-11-24.
