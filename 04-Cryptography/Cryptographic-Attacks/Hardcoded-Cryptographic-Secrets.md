---
title: Hardcoded Cryptographic Secrets
aliases:
  - Hardcoded Keys
  - Embedded Secrets
tags:
  - cryptography
  - key-management
  - implementation
  - source-code
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Hardcoded Cryptographic Secrets

> [!info]+ Key idea
>
> A hardcoded cryptographic secret is a key, password, or token written directly into source code or firmware. Anyone who can read the code or binary obtains the secret, so the encryption or authentication it protects provides no real security.

---

## Definition and Scope

Hardcoded secrets are secret values embedded in source code, compiled binaries, configuration shipped with software, or firmware. Because code is often readable by many people — developers, users, or anyone who obtains a binary — the secret is effectively public.

This is an implementation and key-management failure, not an algorithm weakness. It is a specific, severe form of [[Insecure-Key-Storage]]. Common examples include hard-coded API keys, encryption keys in mobile apps, default passwords in devices, and signing keys in firmware.

> [!warning]+ Classification
>
> Hardcoding a secret defeats the purpose of secrecy. Obfuscation only delays discovery. The examples here use invented values and local files only.

---

## Historical Background

Hardcoded secrets have been a persistent problem since software began embedding credentials. They appear frequently in mobile applications, where an attacker can extract a string from an app binary and use it to access backend services. Default credentials in routers and IoT devices are a related problem: the "secret" is identical across every device and published in manuals.

Automated secret scanning of source repositories has revealed enormous numbers of exposed keys. Attackers use scanners to find them quickly after a public commit. Standards and guidance, including OWASP and CWE, classify hardcoded credentials as a serious weakness. See `07-Web-Security/` and `11-Identity-and-Access-Management/` for related secret-handling practices.

---

## Target Algorithms and Protocols

Hardcoded secrets affect:

- API keys and tokens embedded in mobile or desktop applications.
- Encryption keys in firmware or client software, including DRM and license systems.
- Hardcoded passwords or default credentials in devices.
- Hardcoded HMAC keys or signing keys in source code. See [[HMAC]] and [[RSA-Digital-Signatures]].
- Certificate private keys bundled with applications.

They do not indicate any flaw in the cryptographic algorithm; the key is simply not secret.

---

## Required Conditions and Attacker Capabilities

- Access to the source code, repository, binary, firmware image, or device.
- Ability to extract the secret string or reverse-engineer where it is used.
- Knowledge of what the secret protects, to exploit it against the corresponding service or data.

Often the attacker needs only basic tools: a text search, a strings command, or a decompiler.

---

## Technical Foundation

The core issue is that secrecy cannot be maintained in a value that ships with software. Kerckhoffs's principle states that a system should remain secure even if everything except the key is public. Hardcoding the key violates this because the key becomes part of the public artifact. See [[Kerckhoffs-Principle]].

Common misconceptions include:

- Obfuscation: encoding or encrypting a key inside a binary only hides it briefly; the decryption logic must also be present and can be reversed.
- "Only in the client": any secret in a client is readable by whoever controls the client.
- "Private repository": secrets in history remain exposed to anyone with past or future access, and can leak through logs or forks.

The correct approach is to keep secrets on the server side, distribute them through secure provisioning, or derive them at runtime from a protected source such as a hardware-backed keystore. Per-installation or per-device keys limit the damage if one is extracted. See [[Insecure-Key-Storage]].

---

## Attack Mechanism

- Obtain the software artifact: source, binary, firmware, or device image.
- Search for high-entropy strings, key-format patterns, or known credential names.
- Extract the secret and identify what it protects.
- Use it to decrypt data, call APIs, sign messages, or authenticate.
- Reuse it across all installations that share the same hardcoded value.

---

## Step-by-Step Conceptual Demonstration

Objective: show how easily a hardcoded secret is extracted from a local file, offline.

Dependencies: Python 3.11 standard library.

The example writes a toy config file with a hardcoded key and uses a simple search to find it. No real service is contacted.

```python
config = '''
# Local lab configuration, invented values only
service = "example-lab"
api_key = "LAB-TOY-KEY-1234567890"
'''

with open("lab_config.ini", "w") as f:
    f.write(config)

with open("lab_config.ini") as f:
    for line in f:
        if "api_key" in line:
            print("found hardcoded secret:", line.strip().split("=")[1].strip())

import os
os.remove("lab_config.ini")
```

The example writes a config string and scans for the `api_key` line. Expected output: `found hardcoded secret: "LAB-TOY-KEY-1234567890"`. This is illustrative and not recorded from a verified run.

Common errors include believing base64 encoding or simple obfuscation protects the key and reusing one hardcoded value across all deployments. Production limits: real extraction uses decompilers and binary analysis, but the principle is the same. A safe environment is a local directory with invented values.

---

## Security Impact

Extracted secrets let attackers access backend services, decrypt protected data, forge signatures, and impersonate legitimate clients. Because hardcoded values are often shared across all installations, one extraction compromises every user. Rotation is difficult because the secret is baked into released software.

---

## Detection

Detection includes static analysis and secret scanning in CI, searching binaries for high-entropy strings, and reviewing code for credential literals. Runtime monitoring can flag the use of a known leaked key across many clients. Regular audits of repositories and release artifacts are effective.

---

## Prevention and Mitigation

- Never place secrets in source code or shipped binaries. Use secret managers or secure provisioning. See [[Insecure-Key-Storage]].
- Keep secrets server-side; do not trust client-side keys for security decisions.
- Use per-installation or per-device keys with hardware-backed storage where possible.
- Add automated secret scanning to continuous integration and remove secrets from repository history if exposed.
- Rotate any secret that was ever committed, because history preserves it.
- Use short-lived tokens and authentication that does not rely on a permanent embedded secret.

---

## Current Relevance

Hardcoded secrets remain extremely common and are among the easiest vulnerabilities for attackers to exploit. They are not an algorithm issue and are fully preventable with proper secret management. Automated scanning has reduced but not eliminated the problem.

> [!important]+ Practicality statement
>
> Highly practical and widespread. Not a threat to the algorithm but to the deployment. The defence is external secret management, per-device keys, server-side trust, and secret scanning in CI.

---

## Related Concepts

A specific form of [[Insecure-Key-Storage]] related to [[Key-Reuse]] and [[Weak-Random-Number-Generation]]. Violates [[Kerckhoffs-Principle]]. Applies to [[HMAC]] keys and API secrets. Cross-domain: `07-Web-Security/`, `11-Identity-and-Access-Management/`, and `12-Security-Standards-and-Frameworks/`.

---

## References

- MITRE. *CWE-798: Use of Hard-coded Credentials*. https://cwe.mitre.org/data/definitions/798.html — Accessed 2026-11-24.
- MITRE. *CWE-321: Use of Hard-coded Cryptographic Key*. https://cwe.mitre.org/data/definitions/321.html — Accessed 2026-11-24.
- OWASP Foundation. *OWASP Cheat Sheet Series: Key Management Cheat Sheet*. https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html — Accessed 2026-11-24.
- National Institute of Standards and Technology. *NIST SP 800-57 Part 1 Revision 5: Recommendation for Key Management*. 2020. https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf — Accessed 2026-11-24.
- National Institute of Standards and Technology. *SP 800-63B: Digital Identity Guidelines*. 2017. https://pages.nist.gov/800-63-3/sp800-63b.html — Accessed 2026-11-24.
- Menezes, A. J., Oorschot, P. C. van, and Vanstone, S. A. *Handbook of Applied Cryptography*, Chapter 1. CRC Press, 1996. http://cacr.uwaterloo.ca/hac/ — Accessed 2026-11-24.
