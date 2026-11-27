---
title: Requirement 3 — Protect Stored Account Data
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Advanced
tags:
  - pci-dss
  - requirement-3
  - encryption
  - key-management
  - tokenization
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI DSS v4.0.1 document library
---

# Requirement 3 — Protect Stored Account Data

Requirement 3 addresses the data that an organization keeps. If an attacker steals a database or a backup, the account numbers inside it should be unreadable. The requirement also limits what may be kept at all. This note explains the objective, the risk, the protection methods, and the evidence that supports an assessment. Normative requirement text and testing procedure identifiers are not reproduced.

> [!info]+ Key idea
>
> Stored account data must be rendered unreadable, and sensitive authentication data must not be kept after authorization. The strength of the control depends as much on key management as on the encryption algorithm.

## Objective

The objective is to protect stored account data. The outcome has two parts. First, the organization keeps only the data it needs and for no longer than it needs it. Second, any account data that is stored is unreadable to someone who obtains the storage without the proper keys.

The requirement also covers display. A system that shows a full account number to every user creates the same exposure as a database that stores it in readable form. Display controls and storage controls work together.

## Risk addressed

Databases are copied every day. Backups move to object storage. Replicas sit in other regions. Logs are shipped to central platforms. An attacker who gains access to any of these copies can take the data away and attempt to use it offline. Encryption at rest with a key stored next to the data does not help in that case.

Insiders create another risk. A person with legitimate database access may export a table. A report tool may allow a query that returns full numbers. A customer service agent may see more digits than needed. Limiting display and storage reduces the damage from both external and internal threats.

A third risk is retention. Old data remains valuable long after the business need disappears. A number stored for a refund five years ago is still a number that can be used for fraud. A documented retention schedule and enforced deletion reduce that exposure.

## What the requirement asks for in our own words

At a practical level the organization must do the following.

Do not retain sensitive authentication data after authorization. This includes full track data, verification codes, and personal identification numbers or their blocks. The rule applies even when the data is encrypted.

Render stored primary account numbers unreadable. Use encryption, tokenization, or a strong one-way function as appropriate. Choose the method based on how the value must be used later.

Limit display. Show only the digits a role needs. Customer service usually needs the last four digits. A full number should be visible only where a specific process requires it.

Manage keys properly. Protect keys, separate them from encrypted data, restrict access, rotate them, and keep records of their lifecycle. A strong cipher with poor key handling is a weak control.

Document retention. State how long each data store keeps account data and enforce the period. Address backups and replicas in the plan.

Protect keys used for stored data with the same care as the data itself. Store them in a hardware security module, a key management service, or an equivalent controlled system. Never place a key in application source code or in a configuration file that application users can read.

## Protection methods

Four methods appear in payment environments. They are not interchangeable.

Reversible encryption converts the number into ciphertext and allows an authorized process to recover it. It suits recurring billing and settlement flows. Its weakness is key management. Anyone who obtains both the ciphertext and the key has the number.

Tokenization replaces the number with a value that has no value outside the issuing system. The mapping stays with a token service provider. The merchant stores the token. Its weakness is dependency and the need to protect the tokenization boundary.

Truncation permanently removes digits. A truncated value cannot initiate a payment. It is useful for reporting and support. Its weakness is that the full number is no longer available if a later process needs it.

One-way hashing produces a fixed value that cannot be reversed. It suits search and duplicate detection. Its weakness is guessing. Card numbers have a limited structure, so a keyed hash with a protected secret is stronger than a plain hash.

```mermaid
flowchart TD
  A["Account data to store"] --> B{"Needed later in readable form"}
  B --> C["Yes: encryption or tokenization"]
  B --> D["No: truncation or keyed hash"]
  C --> E["Protect keys and boundaries"]
  D --> F["No secret needed for truncation"]
  E --> G["Retention schedule"]
  F --> G
  G --> H["Encrypted backups and replicas"]
```

The diagram shows a decision path. If a process must later recover the number, use encryption or a token and protect the key or the boundary. If no process needs recovery, truncation or a keyed hash is enough. Every branch ends with retention and backup handling, because old copies can undo the control.

## Key management in detail

Key management is the set of processes that create, distribute, store, rotate, back up, and retire cryptographic keys. It is the part of encryption that most often fails.

Generation should use a cryptographically secure random source and the correct key length for the algorithm. A key generated from a password or a guessable value is weak. Distribution should place the key directly into a protected system rather than passing it through email or a ticket. Storage should keep the key in a hardware security module, a managed key service, or an equivalent store with strict access control. Use should be limited to the identities and services that need it, with every use logged.

Rotation replaces a key with a new one after a defined period or after a suspected exposure. Rotation requires a plan for data encrypted with the old key. Some systems support multiple active keys so that old data can be decrypted while new data uses the new key. Others require re-encryption. Backups of old data may still use old keys, so key retirement must account for the full retention period.

Separation of duties matters. The person who authorizes a key operation should not be the only person able to perform it. Access to keys should be reviewed like any other privileged access. A key that belongs to a departed employee should be revoked.

## Hashing and keyed hashing in practice

A one-way function maps an input to a fixed-length output. For passwords, a slow salted function is standard. For primary account numbers, the situation is different. A card number has structure. The issuer identifier is often known, the last four digits may be displayed, and the remaining digits are a limited range. An attacker with a stolen hash table can guess the unknown digits at high speed if the hash is fast and unsalted.

A keyed hash, often implemented as a keyed message authentication code, combines a secret key with the value before hashing. An attacker who has the hash table but not the key cannot test guesses offline. The key must be protected as carefully as an encryption key. It should reside in a key service, be rotated, and have restricted access. A keyed hash does not allow recovery of the number. It supports comparison and lookup, which is often all that a support or analytics system needs.

Plain hashing still has a place when the input has high entropy. A randomly generated token with many possible values is harder to guess than a card number with visible digits. The design decision should be based on the input, not on the label hash. Document why the chosen approach is appropriate. An assessor will ask how an attacker could test guesses and whether the design resists that.

Hashing also affects matching. Two systems that hash the same number with different keys cannot compare values. A shared key or a shared token service is needed. That sharing creates a new trust boundary and should be documented.

## Retention schedules and deletion

A retention schedule states what data is kept, why, and for how long. It should be approved by the data owner and reviewed on a defined cycle. Each row should name the store, the data elements, the business purpose, the retention period, and the deletion method. Account data that has no stated purpose should be deleted.

Deletion must be real. Removing a row from a live table may not remove it from a replica, a backup, a log, or an analytics export. A deletion procedure should list every derivative store. An automated job can apply the rule and write a dated record. A periodic discovery scan confirms that old values are gone.

Backups deserve special treatment. If a backup must be kept longer than the live record for disaster recovery, document the reason. Ensure that the backup is encrypted and that its keys remain available for the full period. When the backup expires, destroy it using a method appropriate to the media. For cloud object storage, verify that versioning and snapshots are included in the deletion.

A retention schedule is useful evidence because it shows intent and enforcement together. Pair it with deletion records and discovery results. A schedule with no records looks like a document written for an assessment. Records with dates show that it operates.

## Implementation guidance

1. Inventory every store of account data, including databases, logs, backups, replicas, and analytics exports.
2. For each store, decide whether a readable value is needed. Choose the protection method from that decision.
3. Remove sensitive authentication data from every flow after authorization. Check logs and queues specifically.
4. Implement display masking in the application layer, not only in the database view. Different roles should see different values.
5. Use a managed key service or hardware module. Remove keys from source code and images.
6. Define a retention schedule for each store. Address backups with an expiry or a scrubbing process.
7. Add automated checks for readable numbers in sampled storage and for keys in code repositories.
8. Record the algorithm, key length, key owner, rotation date, and scope for each protected store.
9. Test restoration from a backup to confirm that decryption works with the current key set.

A common design error is to encrypt a database column with a key held in an environment variable on the same host. An attacker who gains control of the host obtains both. A better design keeps the key in a separate service and grants the application an identity that can use it without reading it. The service logs each operation. That separation is the difference between a control that works during a breach and one that only works during an assessment.

## Relevant systems

Systems involved include payment databases, replicas, backup storage, object storage, log platforms, message queues, analytics pipelines, tokenization services, key management services, hardware security modules, and the applications that read and write the data. Reporting tools and customer service applications matter because of display.

Development environments matter too. A copy of production data moved into a test database can carry readable numbers into a less controlled environment. Test data should be synthetic. The practice is described in [[27-Secure-Software-Development-PCI]].

## Evidence to collect

Useful evidence includes a data inventory, schema documentation that shows which columns are protected, configuration exports that show encryption settings, key management policies, key rotation records, access records for the key service, display screenshots from sampled roles, retention schedules, deletion records, and discovery scan results.

Evidence should show both design and operation. A policy that says keys are rotated is weak. A dated rotation record with the key identifier and the scope is strong. A statement that numbers are masked is weak. A screenshot of the application as a support user with only the last four digits visible is strong.

## How testing works conceptually

An assessor examines the inventory and storage configuration, inspects sampled data to confirm that values are unreadable, asks how keys are managed, and reviews retention records. The assessor may look for sensitive authentication data in logs. Exact testing procedure identifiers are not reproduced here.

An internal team can run the same checks continuously. A discovery scanner can search sampled storage for readable numbers. A code scanner can look for embedded keys. A scheduled report can show key age and rotation status. These records provide evidence across the year.

## Common findings

Common findings include readable primary account numbers in a database column, verification codes in logs, keys stored in application code, an encryption key on the same host as the data, a key that has never been rotated, a backup that holds cleartext data from before an encryption project, a support tool that displays full numbers, and a retention schedule with no enforcement.

Another pattern is a tokenization project that stores both the token and the original number. A third is a key management service with broad access granted to a whole team. A fourth is a test environment populated with a copy of production data.

## Remediation

Remediation starts with the data at rest. Encrypt or tokenize the protected store with a properly managed key. Remove any sensitive authentication data from logs and queues. Change the display layer to mask values. Then address the copies. Scrub or expire old backups. Restrict key access and rotate keys that may have been exposed. Remove keys from code and rotate them after removal.

Track the work with a register that names each store, the chosen method, the owner, and the completion date. Verify with a fresh discovery scan. If a store cannot be remediated immediately, document an interim control and a date. Do not mark the item closed until the copies are addressed.

## Practical example: encrypting a synthetic value

Purpose: demonstrate authenticated encryption of a synthetic account number using a key supplied through an environment variable. Prerequisites: Python 3.8 or later and the cryptography package. Installation: run `python -m pip install cryptography` in a virtual environment. Dependencies: the cryptography package. No real card data is used.

```python
import base64
import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

def load_key():
    raw = os.environ.get("SYNTHETIC_KEY_B64")
    if not raw:
        raise RuntimeError("set SYNTHETIC_KEY_B64 to a base64 32-byte key in the lab")
    key = base64.b64decode(raw)
    if len(key) != 32:
        raise ValueError("key must be 32 bytes")
    return key

def encrypt(value, key):
    nonce = os.urandom(12)
    encrypted = AESGCM(key).encrypt(nonce, value.encode("utf-8"), None)
    return base64.b64encode(nonce + encrypted).decode("ascii")

def decrypt(blob, key):
    raw = base64.b64decode(blob)
    return AESGCM(key).decrypt(raw[:12], raw[12:], None).decode("utf-8")

if __name__ == "__main__":
    key = load_key()
    token = encrypt("4111111111111112", key)
    print("ciphertext length:", len(token))
    print("round trip ok:", decrypt(token, key) == "4111111111111112")
```

Explanation: AES-GCM provides authenticated encryption, which detects tampering. A fresh twelve-byte nonce is generated for each encryption and stored with the ciphertext. The key is read from an environment variable so that it is not embedded in code. In production a managed key service would supply the key instead.

Execution: in a lab shell, generate a synthetic key with a command such as `python -c "import os,base64;print(base64.b64encode(os.urandom(32)).decode())"`, set it as `SYNTHETIC_KEY_B64`, then run the script. Expected output format: a ciphertext length and a boolean round-trip result. The script does not print the plaintext or the key. Error handling: a missing or wrong-sized key raises a clear error. Security considerations: the example is for learning, uses a synthetic value, and does not replace a validated key management design. Limitations: a single field does not protect a database, associated data is not used, and key storage is not addressed. Testing method: change one character of the ciphertext and confirm that decryption raises an authentication error. Code validation status: NOT_TESTED.

## Operational considerations

Encryption is easy to demonstrate and hard to operate. The difficult parts are key rotation, backup decryption, and access control. Test a full restore from backup at least on a defined cycle. A restore that fails because the key was rotated incorrectly is a serious availability event. Keep a record of key identifiers used by each data set so that a restore can find the right key.

Monitoring should cover attempted access to key material. A request from an unexpected service or identity is a strong signal. Alert on it. Review key access records along with other privileged activity. A key service that logs every operation becomes useful evidence for both Requirement 3 and Requirement 10.

Retention enforcement needs automation. A scheduled job that deletes records past the retention date produces dated evidence. Include backups and replicas. If old backups are kept for disaster recovery, document why and ensure that they are encrypted with keys that remain available but are not used for current data.

## Questions readers often ask

Is a hash enough for a primary account number? A plain hash is vulnerable to guessing because the input space is limited. A keyed hash with a protected secret is much stronger. The standard allows one-way functions when implemented appropriately, so the design must be reviewed carefully.

Does encryption of the whole disk satisfy the requirement? It can protect storage media, but it does not protect against an application user who can query the database. The requirement is about rendering the data unreadable in the context of the threat. Application-level or column-level protection is usually needed as well.

Can a merchant ever store a verification code? Not after authorization. A merchant should design flows so that the value is never received or immediately discarded.

Does tokenization remove all obligations? No. It removes the readable number from the merchant's systems. The token, the boundary, and the service provider remain part of the environment.

## Data flow and display controls

Protection at rest is only one point in the data life. A number may be encrypted in the database and then decrypted by an application and written to a report. The report becomes a new store. A number may be masked on screen and then included in a printed invoice. The invoice becomes a new store. A number may be sent to an analytics platform that keeps raw events. The platform becomes a new store.

A data flow diagram makes these copies visible. Draw it from capture to authorization to storage to reporting to deletion. Mark each point where the value is readable. For each point, decide whether the readability is necessary. If it is not, mask or truncate there. If it is, apply the same protection and access control as the primary store.

Display controls should be enforced centrally. A helper function that masks values for all user interfaces is safer than masking code repeated in each screen. Role-based rules decide how many digits each role sees. Audit the display by testing with a low-privilege account. A screen that looks correct for an administrator may still expose data to a support user.

## Limitations and trade-offs

This note does not quote normative requirement text or testing procedure identifiers. The algorithms and key lengths mentioned are examples of modern practice. The current standard should be consulted for the exact expectations. A strong cipher cannot compensate for poor key handling.

The code example uses a synthetic value and a local environment variable for learning only. Do not use it to protect real account data. A production design needs a managed key service, access control, logging, rotation, and a tested recovery process. The choice among encryption, tokenization, hashing, and truncation should be revisited whenever a payment flow changes.

Encryption adds latency and operational complexity. Tokenization adds a dependency. Hashing removes the ability to recover the value. Truncation removes information. Each choice has a cost, and the right choice follows the business need. Document the reason for each choice so that a future reviewer understands the design.

A final consideration is scope reduction through data minimization. The best protected number is the one the organization never holds. A merchant that moves collection to a validated payment page and stores only a token has a much smaller exposure than one that stores encrypted numbers. The decision should be made deliberately, with the acquirer confirming the validation consequences. Data minimization is a design choice that reduces risk more reliably than any single control.

## Related requirements and notes

Requirement 4 protects data in transit. Requirement 7 restricts who can reach stored data. Requirement 9 covers physical protection of media. Requirement 10 logs access. See also [[02-Cardholder-Data-and-Sensitive-Authentication-Data]], [[12-Requirement-4-Encryption-in-Transit]], and [[24-TLS-and-Key-Management]].

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI Data Security Standard](https://www.pcisecuritystandards.org/standards/pci-dss/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-57 Part 1 Revision 5](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [PCI Token Service Provider Standard](https://www.pcisecuritystandards.org/standards/token-service-provider-tsp/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC Glossary](https://www.pcisecuritystandards.org/glossary/) — PCI Security Standards Council. Accessed 2026-11-27.
