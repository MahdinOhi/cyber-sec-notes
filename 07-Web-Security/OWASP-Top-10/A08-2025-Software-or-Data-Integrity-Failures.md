---
title: A08 2025 Software or Data Integrity Failures
aliases:
  - A08 Software or Data Integrity Failures
  - Software and Data Integrity Failures
tags:
  - web-security
  - owasp
  - integrity
  - deserialization
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# A08:2025 Software or Data Integrity Failures

Software or Data Integrity Failures stays at eighth place in the 2025 OWASP Top 10. The 2021 name was Software and Data Integrity Failures. The category focuses on failures to maintain trust boundaries and to verify the integrity of software, code, and data artifacts at a lower level than [[A03-2025-Software-Supply-Chain-Failures]]. This note explains integrity, how it fails, and how to verify it.

> [!info]+ Key idea
>
> Integrity means data or code has not been changed without permission. This category covers unsigned updates, unsafe deserialization, and trusting objects that cross a trust boundary without verification. The defense is signatures, hashes, and safe parsing.

## Fundamentals

### What integrity means

Integrity is one of the three goals of information security, alongside confidentiality and availability. A system has integrity when data is accurate and unmodified by unauthorized parties. Confidentiality asks who can see data. Integrity asks whether data can be trusted.

In web applications, integrity failures often involve objects that move between systems. Examples include serialized objects, update packages, cached data, and configuration loaded from a remote source. If the receiver trusts the object without verifying it, an attacker can change its meaning.

> [!note+] Difference from A03
>
> A03:2025 covers the broad supply chain: dependencies, build systems, and distribution. A08:2025 covers lower-level integrity checks, such as whether a specific update is signed or whether a deserialized object can be trusted. The two categories overlap but sit at different levels.

### Common integrity failures

- Insecure deserialization of untrusted data.
- Unsigned or unverified software updates.
- Trusting data from a cookie or a hidden field without a signature.
- Loading configuration or code from an untrusted location.
- Skipping integrity checks on cached or queued data.
- Using a hash for authenticity when a signature or message authentication code is required.

### Terminology

- Serialization (converting an object into a format that can be stored or transmitted).
- Deserialization (rebuilding an object from that format).
- Signature (a cryptographic proof that data came from a key holder and was not changed).
- Message authentication code (MAC, a keyed checksum that proves integrity and origin).
- Hash (an unkeyed digest; it detects accidental change but does not prove origin).
- Replay (resending a valid old message to trigger an old action).

## Technical internals

### Trust boundaries for objects

An object crosses a trust boundary when it moves from a client to a server, from one service to another, or from storage into memory. At that point the receiver must decide whether to trust its structure. Insecure deserialization happens when the receiver rebuilds a live object from attacker-controlled bytes and then acts on it.

The diagram below shows a typical deserialization path and the safer alternative.

```mermaid
flowchart TD
  Raw["Untrusted serialized bytes"] --> Parser["Deserializer"]
  Parser --> Obj["Live object with behavior"]
  Obj --> Use["Application logic"]
  Use --> Risk["Gadget chain executes"]
  Raw --> Safe["Parse to plain data"]
  Safe --> Validate["Schema and type validation"]
  Validate --> Map["Map to a local allowlisted type"]
  Map --> Use2["Application logic"]
```

The vulnerable path rebuilds an object with behavior and lets attacker-chosen types trigger code. The safe path parses bytes into plain data, validates against a schema, and maps to a known local type. The key idea is to avoid letting input choose which classes are instantiated.

### Insecure deserialization by language

- Python: `pickle` can execute arbitrary code during loading. Never load pickle data from an untrusted source.
- Java: native serialization and libraries that accept class names from input can invoke gadget chains.
- PHP: `unserialize` can trigger object injection through magic methods.
- .NET: `BinaryFormatter` is unsafe and should not be used on untrusted data.
- JavaScript: `JSON.parse` is data-only and safer, but prototype pollution can still occur when keys are merged unsafely.

Use data-only formats such as JSON with schema validation. When object reconstruction is needed, use allowlists of types and avoid magic methods with side effects.

### Signed updates and authenticity

An update mechanism must verify that a package came from the vendor and was not modified. A signature provides that proof. A plain hash does not, because an attacker who can replace the package can also replace the hash. Distribute the public key through a trusted channel and pin it in the client. Check the signature before installing anything.

### Cookies and client-side state

A cookie is client-held storage. Any value in it can be changed by the user. If the server trusts a role or a price stored in a cookie, an attacker can alter it. Sign the value with a server-side key, or better, store only an opaque session identifier and keep the real state on the server. The Session Management notes in the Authentication Security folder cover this pattern.

## Security analysis

### Threat model

The attacker controls serialized bytes, an update artifact, or a client-held value. Prerequisites vary. Deserialization attacks need a feature that accepts such data. Update attacks need a position on the distribution path or the ability to replace a file. Cookie tampering needs only browser tools.

The attack surface includes file uploads, message queues, inter-service payloads, update endpoints, and cookies.

### Impact

- Remote code execution through a deserialization gadget chain.
- Installation of malicious updates.
- Privilege escalation through tampered identity attributes.
- Data corruption when queued messages are altered.
- Replay of old authenticated messages.

### Detection

1. Search for deserialization of input from users or network sources.
2. Identify formats that carry type information, such as pickle or Java serialization.
3. Review update paths for signature verification.
4. Check whether any authorization or pricing decision reads from a client-held value.
5. Confirm that message queues and caches are authenticated and integrity protected.
6. Monitor for unexpected new classes or files after processing input.

> [!warning]+ Safety boundary
>
> Practice deserialization tests only in isolated labs with dummy payloads. Do not run gadget chains against real systems.

### Prevention principles

1. Avoid deserializing untrusted data into active objects.
2. Use data-only formats with schema validation.
3. Allowlist types when reconstruction is unavoidable.
4. Sign updates and verify before installation.
5. Keep sensitive state on the server, referenced by opaque identifiers.
6. Use message authentication codes for integrity plus origin.
7. Pin public keys for signature verification.
8. Reject messages that fail verification and log the event.

## Practical implementation

### Vulnerable and secure deserialization in Python

```python
# Vulnerable illustrative deserialization for a local lab only.
import pickle

def load_token_vulnerable(data: bytes):
    return pickle.loads(data)  # Can execute code during load.
```

```python
# Secure alternative using JSON with schema validation.
import json

def load_token_secure(data: bytes):
    obj = json.loads(data.decode("utf-8"))
    if not isinstance(obj, dict):
        raise ValueError("invalid token")
    if set(obj.keys()) != {"user_id", "expires"}:
        raise ValueError("unexpected fields")
    if not isinstance(obj["user_id"], int) or not isinstance(obj["expires"], int):
        raise ValueError("invalid types")
    return obj
```

Explain the code. The vulnerable version passes attacker bytes to `pickle.loads`, which can construct objects and run code. The secure version parses JSON into plain data, checks the exact key set, and validates types. Dependencies are Python 3.11 standard library only. Expected output is a dictionary for valid input and an error otherwise. Security implication: data-only formats remove the execution surface. A common error is adding a custom JSON decoder that instantiates classes. Verify by sending a crafted pickle in the lab and confirming the secure function rejects non-JSON input.

### Verifying a signed update artifact

```bash
openssl dgst -sha256 -verify lab-public-key.pem -signature update.sig update.bin
```

Purpose: the command verifies that `update.bin` was signed by the matching private key. `-verify` takes the public key, `-signature` the signature file, and the last argument is the artifact. Prerequisites are OpenSSL, a local public key, and dummy artifacts in a lab. Expected output is `Verified OK` for a valid pair and a failure otherwise. Security implication: verification must happen before installation, and the public key must be trusted. A common error is fetching the key from the same untrusted channel as the artifact. Verify by modifying one byte of the artifact and confirming failure.

### Signing a server-held cookie value

```python
# Illustrative signed value using itsdangerous in a lab.
from itsdangerous import URLSafeSerializer

serializer = URLSafeSerializer("LOCAL_DUMMY_SECRET")

def issue(value):
    return serializer.dumps(value)

def read(token):
    return serializer.loads(token)  # Raises on tampering.
```

Explain the code. `URLSafeSerializer` signs a value with a secret kept on the server. `issue` produces a token. `read` verifies the signature and returns the original value. A changed token raises an error. Dependencies are Python 3.11 and `itsdangerous`. Expected output is a signed string and the recovered value. Security implication: signing proves integrity, but it does not hide the value; use encryption if confidentiality is needed. A common error is storing secret keys in source code. Verify by editing one character of the token in the lab and confirming rejection.

## Advanced topics

### Prototype pollution

JavaScript applications can be vulnerable when untrusted keys are merged into objects. A key such as `__proto__` can change the prototype of a base object. Defenses include rejecting dangerous keys, creating objects with a null prototype, and using maintained merge libraries with protections. This is an integrity issue because object structure is changed without permission.

### Integrity in distributed systems

Queues and caches often sit inside a trusted network, but that network may not be trustworthy. Authenticate producers, sign messages, and verify at the consumer. Use mutual transport security between services. Treat internal traffic with the same suspicion as external traffic when it crosses an organizational boundary.

### Relationship to other categories

A08 overlaps with A03 when a compromised dependency delivers an unsigned artifact, with A04 when signature verification is skipped, and with A02 when a cache is misconfigured. Map to A08 when the root cause is a missing integrity check on an artifact or object. Supply chain breadth belongs in A03.

## Summary

A08:2025 Software or Data Integrity Failures covers unsafe deserialization, unverified updates, and trust in client-held objects. The name changed slightly from the 2021 edition, but the rank is unchanged. The durable defenses are data-only formats, schema validation, type allowlists, signatures with trusted keys, and keeping sensitive state on the server.


## Review questions with worked answers

Question one. What changed in the name from 2021? The 2021 name used "and" and the 2025 name uses "or". The rank stayed at eighth.

Question two. How does A08 differ from A03? A03 covers the broad supply chain of dependencies, builds, and distribution. A08 covers lower-level integrity checks on specific artifacts and objects.

Question three. Why is pickle dangerous with untrusted data? Loading can construct objects and execute code through gadget chains. Use data-only formats.

Question four. Is a hash enough to authenticate a file? No. An attacker who replaces the file can replace the hash. Use a signature or a keyed message authentication code.

Question five. What is prototype pollution? Changing an object's prototype by merging untrusted keys. Defenses include rejecting dangerous keys and using null-prototype objects.

Question six. Why keep sensitive state on the server? A client-held value can be changed by the user. An opaque session identifier is safer than a signed role field.

## Extended scenario: deserialization in a message queue

A service reads messages from a queue and deserializes them into objects. The producer is another service, but that service could be compromised. The safest design parses JSON into plain data, validates against a schema, and maps to known local types. Avoid letting input choose which class is instantiated.

If object reconstruction is unavoidable, use an allowlist of types and avoid magic methods with side effects. Add a test that sends a message with an unexpected type name and confirms rejection. Log the event for detection.

```python
# Illustrative schema validation for a local lab.
ALLOWED_TYPES = {"order_created", "order_paid"}

def parse_event(raw):
    event = json.loads(raw)
    if not isinstance(event, dict):
        raise ValueError("invalid event")
    if event.get("type") not in ALLOWED_TYPES:
        raise ValueError("unexpected type")
    if not isinstance(event.get("id"), int):
        raise ValueError("invalid id")
    return event
```

Explain the code. The parser accepts only known type names and validates field types. Dependencies are Python 3.11 standard library. Expected output is a validated dictionary or an error. Security implication: an allowlist prevents attacker-chosen classes. A common error is adding new types without review. Verify with an unknown type in the lab.

## Extended scenario: verifying an update

An update client downloads a package and a signature. It verifies the signature with a pinned public key before installation. The key must not be fetched from the same channel as the package. If it is, an attacker who controls the channel can replace both. Store the key in the application and rotate it deliberately.

Test verification by changing one byte of a local dummy package. The check must fail. A common error is treating a successful download as proof of integrity.

## Extended scenario: client-held state

A cookie contains a role field. The server reads it to decide whether to show an admin page. An attacker changes the value. The fix stores only an opaque session identifier and keeps the role on the server. If a signed value must travel to the client, use a maintained signing library and a secret kept on the server.

## Extended scenario: mapping the finding

An unsigned update mechanism maps to A08 when the root cause is a missing integrity check. A compromised build runner maps to A03. A JWT with a broken signature check maps to A04 or A07 depending on the failure. Explain the boundary in the report. Both A03 and A08 can appear in one incident, but the root cause decides the primary category.

## Final notes

Integrity means data and code have not been changed without permission. Avoid active deserialization of untrusted data, verify signatures with trusted keys, keep sensitive state on the server, and use message authentication codes where origin matters. Never substitute an unkeyed hash for a signature.


## Review questions continued

Question seven. What is a gadget chain? A sequence of existing classes and methods that an attacker triggers during deserialization to perform an action. The fix is to avoid active deserialization of untrusted data.

Question eight. Why treat upstream API responses as untrusted? An upstream service can be compromised or return malformed data. Validate fields, types, and sizes before use.

## Extended scenario: cached data integrity

A service caches a signed object from another system. It reads the object on every request without rechecking the signature. An attacker who can poison the cache can change behavior. Verify the signature when writing to the cache, and reverify when the data is security-critical. Keep cache writes authenticated.

The same issue appears in queued messages. A consumer that trusts a message because it came from an internal queue is relying on network position. Authenticate producers and validate messages at the consumer.

## Extended scenario: signature verification in a client

A desktop client downloads updates and verifies a signature. The public key is bundled with the client. An attacker cannot replace the key without modifying the client binary. Test the failure path by corrupting a local dummy artifact. The client must refuse to install. A client that logs a warning and continues is effectively unverified.

Key rotation needs a plan. Support the old and new keys during a transition, then retire the old one. Document the process so an emergency rotation is possible.

## Extended scenario: avoiding mass assignment consequences

A framework binds request fields to model attributes. An attacker adds a field for a protected property. The fix uses an explicit input schema that lists allowed fields. Apply the same discipline to responses with an explicit output schema so hidden fields do not leak. This pattern also supports A01 and A03 controls.

## Extended scenario: mapping the finding (continued)

An unsafe deserialization that leads to code execution maps to A08. A missing signature check on an update delivered through a compromised channel can map to A03 as well. Choose A08 when the root cause is the integrity check itself. Choose A03 when the root cause is the supply path. Write the reasoning in the report so a reader can follow the decision.

## Final notes (continued)

Integrity failures involve trusting objects without proof that they are unchanged. Use data-only formats, schema validation, type allowlists, signatures with trusted keys, and server-held state. Keep the verified 2025 name and explain the boundary with A03.


## Final verification note

Integrity means an artifact or object has not been changed without permission. Avoid active deserialization of untrusted data, verify signatures with trusted keys, keep sensitive state on the server, and use message authentication codes when origin matters. An unkeyed hash is not proof of origin.

The 2025 name uses or where 2021 used and. Keep the current name in reports. Explain the boundary with A03: A03 is the broad supply path, A08 is the specific integrity check. Record the access date for the OWASP category page and the CWE reference.


## Final note on the integrity boundary

The 2025 name is Software or Data Integrity Failures. The 2021 name used and. The rank stayed at eighth. The category focuses on trust boundaries and verification of artifacts at a lower level than A03 Software Supply Chain Failures.

When you choose between the two categories, look at the root cause. A compromised build input is A03. A missing signature check on the delivered artifact is A08. An unsafe deserialization that executes code is A08. A client-held role field trusted by the server is A08. State the boundary in the report so the developer knows which change to make. Record the access date for the OWASP category page and the CWE reference for deserialization of untrusted data.

## References

- [OWASP Top 10:2025 A08 Software or Data Integrity Failures](https://owasp.org/Top10/2025/A08_2025-Software_or_Data_Integrity_Failures/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Top 10:2025 Introduction](https://owasp.org/Top10/2025/0x00_2025-Introduction/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Deserialization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Python pickle documentation and warning](https://docs.python.org/3/library/pickle.html) — Python Software Foundation. Accessed 2026-11-26.
- [OWASP Insecure Deserialization](https://owasp.org/www-community/vulnerabilities/Deserialization_of_untrusted_data) — OWASP. Accessed 2026-11-26.
- [itsdangerous documentation](https://itsdangerous.palletsprojects.com/) — Pallets. Accessed 2026-11-26.
- [OpenSSL dgst documentation](https://docs.openssl.org/master/man1/openssl-dgst/) — OpenSSL. Accessed 2026-11-26.
- [CWE-502: Deserialization of Untrusted Data](https://cwe.mitre.org/data/definitions/502.html) — MITRE. Accessed 2026-11-26.
