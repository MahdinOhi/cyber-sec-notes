---
title: Key Storage
aliases:
  - Secure Key Storage
  - Protecting Keys at Rest
tags:
  - cryptography
  - key-management
  - storage
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Key Storage

> [!info]+ Key idea
>
> Keys must remain secret for their entire lifetime, not only while being generated. Key storage provides the protected boundary, the access controls, and the audit trail that keep a generated key from becoming a stolen key.

## Introduction and purpose

Key storage is the stage of the key lifecycle in which keying material is held in a location that unauthorised parties cannot read, copy, or modify. It covers far more than a file on a disk: it includes memory protection while a key is in use, encryption of key files, access control lists, hardware boundaries, backup copies, and the logging of every access.

The need for storage protection follows from Kerckhoffs's principle ([[Kerckhoffs-Principle]]): the algorithm is public, so the key is the only secret. If an attacker reads the key from a disk, a configuration file, a container image, or a process dump, the strength of the cipher becomes irrelevant. Storage is therefore where many real compromises occur, even when the algorithms are excellent.

## The complete key lifecycle in context

The diagram below shows the whole lifecycle. Storage is stage 5, between distribution and use. A key that has been generated and distributed but not protected at rest is exposed before it ever encrypts anything.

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

Storage is not a passive waiting room. While a key is in storage it must be available to authorised processes, which means there is always a path from the protected store into application memory. That path is part of storage security, and it is why hardware modules and operating-system keyrings exist: they allow a key to be used without being copied into ordinary application memory.

## How storage failures defeat strong algorithms

A 256-bit AES key stored in a plain-text file with world-readable permissions provides no meaningful security. An attacker does not attack AES; the attacker reads the file. Common failure patterns include:

- Keys committed to source code repositories. Once committed, a secret should be treated as public forever, because git history and mirrors retain it.
- Keys written into environment variables that are visible in process listings, container inspection output, or crash reports. See [[Environment-Variables-Secrets]].
- Keys stored unencrypted on a laptop that can be lost or stolen. Disk encryption such as LUKS or BitLocker helps, but the disk-unlock secret then becomes the new key-storage problem.
- Keys in a database column next to the data they protect. A single SQL injection or backup leak exposes both.
- Keys left in process memory after use and captured in a core dump or swap file.

In every case the algorithm remains mathematically sound and the system is still broken. This is the central lesson of key management: the cipher is rarely the weakest component.

## Storage options and their properties

Four approaches are common, in increasing order of protection:

1. Encrypted key files. A key is wrapped (encrypted) with a key-encryption key derived from a passphrase or stored elsewhere. OpenSSL PKCS#8 encrypted PEM is a standard format. The weakness is that the wrapping secret must itself be stored somewhere.
2. Operating-system key stores. Examples include the Linux kernel keyring, the Windows DPAPI and Credential Manager, macOS Keychain, and the Java KeyStore. These bind keys to a user or machine identity and provide access control and, in some cases, hardware-backed protection.
3. Hardware security modules (HSMs). A dedicated device generates and stores keys so that they never leave the hardware boundary; see [[Hardware-Security-Modules]]. FIPS 140-3 is the relevant validation standard.
4. Trusted Platform Modules (TPMs). A chip on the motherboard provides sealed storage bound to measured boot state; see [[Trusted-Platform-Modules]].

Cloud key management services are a fifth option and are effectively managed HSMs exposed through an API; see [[Cloud-Key-Management]].

## Practical procedure with code

The example below writes an RSA private key to an encrypted PKCS#8 file with restrictive permissions. The passphrase is a dummy laboratory value and must not be used outside a lab.

```python
from cryptography.hazmat.primitives.asymmetric import rsa
from cryptography.hazmat.primitives import serialization
import os

key = rsa.generate_private_key(public_exponent=65537, key_size=3072)
path = "lab-private-key.pem"

pem = key.private_bytes(
    encoding=serialization.Encoding.PEM,
    format=serialization.PrivateFormat.PKCS8,
    encryption_algorithm=serialization.BestAvailableEncryption(b"lab-passphrase-123"),
)

fd = os.open(path, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600)
with os.fdopen(fd, "wb") as f:
    f.write(pem)
print("wrote", path, "with mode 0600")
```

The `O_EXCL` flag prevents overwriting an existing file, and mode `0600` restricts access to the owner. Creating the file with restrictive permissions from the start avoids a window in which another local user could read it. Writing with a temporary name and renaming afterwards is another safe pattern, provided the temporary file is also created with mode `0600`.

Loading the key back requires the same passphrase:

```python
with open("lab-private-key.pem", "rb") as f:
    loaded = serialization.load_pem_private_key(f.read(), password=b"lab-passphrase-123")
print("loaded key size:", loaded.key_size)
```

OpenSSL CLI equivalents:

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 -aes-256-cbc -pass pass:lab-passphrase-123 -out lab-private-key.pem
chmod 600 lab-private-key.pem
openssl pkey -in lab-private-key.pem -passin pass:lab-passphrase-123 -noout -text
```

### A deliberately bad example for comparison

```python
with open("bad-key.pem", "wb") as f:
    f.write(key.private_bytes(
        encoding=serialization.Encoding.PEM,
        format=serialization.PrivateFormat.TraditionalOpenSSL,
        encryption_algorithm=serialization.NoEncryption(),
    ))
```

This file is readable by anyone with access to the directory and is shown only to illustrate the failure. Never create such a file outside an isolated lab, and delete it immediately.

## Verification

Check the protection actually applied:

```bash
stat -c '%a %n' lab-private-key.pem
head -n 1 lab-private-key.pem
grep -c 'ENCRYPTED' lab-private-key.pem
```

Expected lab observations: permissions show `600`; the first line reads `-----BEGIN ENCRYPTED PRIVATE KEY-----`; the encrypted marker appears at least once. An unencrypted PKCS#8 file instead begins with `-----BEGIN PRIVATE KEY-----`, which is the signal that storage protection has failed.

Also verify that an incorrect passphrase is rejected. Loading with a wrong password raises an exception rather than returning a usable key. That behaviour is a useful negative test and is developed further in [[Negative-Tests]].

## Security analysis

Storage protections must match the threat model. A passphrase-encrypted file protects against casual disk access but not against malware running as the same user, because that malware can read the decrypted key from process memory. A TPM or HSM addresses that case by keeping the key inside hardware. Cloud KMS adds fine-grained identity-based access control and audit logging.

Additional controls worth applying:

- Store only one purpose per key. A signing key and an encryption key in the same file encourage accidental reuse; see [[Key-Separation]].
- Separate the wrapped key from the wrapping key. Keeping both in the same directory defeats the wrapping.
- Log each key access with the identity, time, and operation. Logs are detection evidence.
- Avoid printing keys to terminals, logs, or exception messages. Redact secret values in every output path.
- Clear secret buffers where the language and library permit it, and disable core dumps for processes that handle long-term keys.

## Common errors and troubleshooting

- A PEM file that will not load usually has a wrong or missing passphrase, or line-ending damage from copying between Windows and Linux.
- A key that works for one service but not another may have been generated for a different algorithm or curve; check the metadata recorded at generation.
- Permissions set after writing leave an exposure window. Create with the final mode instead.
- Backups silently copy keys into a less protected system. Include backups in the storage policy; see [[Key-Backup]].

## Summary

Key storage turns a generated secret into a protected asset. The practical requirements are encryption at rest, least-privilege access, a hardware boundary where the threat model needs one, and auditable access. Every one of these controls defends the same property: the attacker must not be able to read the key. Because a stolen key instantly reduces a strong algorithm to a useless one, storage deserves as much attention as algorithm choice.

## References

- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management, Part 1: General](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, May 2020. Accessed 2026-11-24.
- [FIPS 140-3: Security Requirements for Cryptographic Modules](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.140-3.pdf) — National Institute of Standards and Technology, March 2019. Accessed 2026-11-24.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — National Institute of Standards and Technology, September 2020. Accessed 2026-11-24.
- [RFC 5208: Public-Key Cryptography Standards (PKCS) #8](https://www.rfc-editor.org/rfc/rfc5208) — IETF, 2008. Accessed 2026-11-24.
- [RFC 5958: Asymmetric Key Packages](https://www.rfc-editor.org/rfc/rfc5958) — IETF, 2010. Accessed 2026-11-24.
- [Python cryptography key serialization documentation](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/serialization/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-24.
