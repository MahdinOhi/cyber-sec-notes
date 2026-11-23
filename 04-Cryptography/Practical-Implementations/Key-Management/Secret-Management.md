---
title: Secret Management
aliases:
  - Secrets Management
  - Application Secret Lifecycle
tags:
  - cryptography
  - key-management
  - operations
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Secret Management

> [!info]+ Key idea
>
> Secret management is the operational system around keys and credentials: who can read them, how they are stored and delivered, when they change, and how every access is recorded.

## Introduction and purpose

A secret is any piece of information that grants access or enables cryptographic protection: API tokens, database passwords, private keys, TLS certificates with private keys, encryption keys, and webhook credentials. Secret management is the set of policies, tools, and procedures that control the full life of those values.

The difference from [[Key-Storage]] is scope. Key storage focuses on protecting keying material. Secret management also covers non-cryptographic credentials, delivery to applications at runtime, rotation workflows, and the audit trail that shows who used what.

The goal is to remove secrets from places where they are hard to control, such as source code, configuration files in repositories, CI logs, and container images, and place them in a system designed for the purpose. OWASP publishes a Secrets Management Cheat Sheet that captured current practice well.

## The complete key lifecycle in context

Secret management wraps the entire lifecycle with policy and enforcement.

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

Every stage needs a policy decision and a log entry. Stage 3, registration, is where a secret gets an owner and a purpose. Stage 4 is where most secret managers deliver values to applications. Stage 6 is where access is logged.

## How failures defeat strong algorithms

A strong encryption key stored in a public repository offers no protection. Common secret-management failures that render cryptography meaningless include:

- Hard-coded credentials in source code or container images.
- Secrets in environment variables visible through process inspection or orchestrator APIs; see [[Environment-Variables-Secrets]].
- Long-lived credentials that are never rotated, so a leak from months ago still works.
- Broad access policies where every service can read every secret.
- Secrets in logs, stack traces, or error messages, including crash reports sent to third parties.
- No revocation path, so a leaked token remains valid until someone remembers to change it.

The cipher is irrelevant when the key itself is public or freely readable.

## Components of a secret management system

A typical system has a secure store, an identity and access layer, an API or agent for delivery, a rotation engine, and an audit log.

The store encrypts secrets at rest, often with a hardware-backed root key. Access control is identity-based: a workload authenticates using a platform identity, such as a cloud role, a Kubernetes service account, or a TPM attestation, and receives only the secrets its policy allows.

Delivery patterns include pull at startup, where the application fetches secrets when it launches; sidecar or agent injection, where a local agent refreshes values; and file mounting, where the orchestrator presents a secret as a temporary file. Each has trade-offs in freshness and exposure.

Rotation is automated where possible. Dynamic credentials, such as short-lived database passwords issued on demand, remove the need to store a long-lived password at all.

Audit logging records every read, write, and rotation with the caller identity and timestamp. Logs are detection evidence and must be protected from tampering.

## Practical procedure with a local example

The example below builds a tiny local secret store using an encrypted JSON file and a password, purely to demonstrate the operations. It is educational and not a replacement for a real secret manager.

```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
from cryptography.hazmat.primitives import hashes
import json, os, secrets

# Dummy lab password and salt. The salt is public but unique per store.
password = b"lab-master-password-789"
salt = secrets.token_bytes(16)
wrapping_key = PBKDF2HMAC(
    algorithm=hashes.SHA256(), length=32, salt=salt, iterations=210000
).derive(password)

store = {}
def put(name: str, value: str) -> None:
    store[name] = value

def save(path: str) -> None:
    nonce = os.urandom(12)
    blob = nonce + AESGCM(wrapping_key).encrypt(
        nonce, json.dumps(store).encode(), salt
    )
    with open(path, "wb") as f:
        f.write(salt + blob)

put("lab/token", "dummy-token-value-abc123")
save("lab-secrets.enc")
print("wrote encrypted store, bytes:", os.path.getsize("lab-secrets.enc"))
```

Loading reverses the process. The salt is stored at the front of the file and used as associated data, so changing it invalidates the ciphertext.

```python
def load(path: str) -> dict:
    with open(path, "rb") as f:
        data = f.read()
    file_salt, nonce, ct = data[:16], data[16:28], data[28:]
    key = PBKDF2HMAC(
        algorithm=hashes.SHA256(), length=32, salt=file_salt, iterations=210000
    ).derive(password)
    return json.loads(AESGCM(key).decrypt(nonce, ct, file_salt))

print("loaded token length:", len(load("lab-secrets.enc")["lab/token"]))
```

The PBKDF2 iteration count is a lab value. Production password-based derivation should follow current OWASP guidance, and a real secret manager would avoid a human password entirely by using a hardware-backed key.

A lint step should catch hard-coded secrets before they reach a repository:

```bash
grep -R -n -P '(password|token|secret)\s*=\s*["'"'][^"'"']+' ./src || true
```

This simple pattern is a starting point, not a complete scanner; dedicated tools such as gitleaks or trufflehog are better.

## Verification

Check that the store file contains no plaintext secret, that an incorrect password fails to load, that the audit log records each access, and that rotation updates the stored value without changing the secret's identifier. A negative test with the wrong password is a good [[Authentication-Failure-Tests]] exercise.

## Security analysis

A secret manager concentrates risk: compromising it exposes many secrets. Mitigate that with strong workload identity, least-privilege policies, hardware-backed encryption, and monitoring. Keep the number of secrets small by using short-lived dynamic credentials where possible.

Never treat a secret manager as a substitute for good design. If an application can dump all secrets through a debug endpoint, the store's strength is bypassed.

## Common errors and troubleshooting

- An application cannot fetch a secret because its workload identity is missing or has the wrong role. Verify the identity before debugging the store.
- Rotation breaks a service that cached the old value indefinitely. Use a refresh mechanism or restart on rotation.
- Secrets appear in CI logs because a build step prints environment variables. Mask values and avoid printing them.
- A developer copies a production secret into a local file for convenience. Enforce separate credentials per environment and scan for leaks.

## Summary

Secret management governs credentials from creation to destruction through a central store with identity-based access, automated rotation, and audit logging. It removes secrets from source code and configuration files and makes their use visible. A strong cipher cannot help if the key is left in a repository, so this operational layer is as important as the cryptographic primitive.

## References

- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management, Part 1: General](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, May 2020. Accessed 2026-11-24.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — National Institute of Standards and Technology, September 2020. Accessed 2026-11-24.
- [NIST SP 800-63B: Digital Identity Guidelines, Authentication and Authenticator Management](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-63b.pdf) — National Institute of Standards and Technology, June 2017. Accessed 2026-11-24.
- [Python cryptography documentation](https://cryptography.io/en/latest/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
