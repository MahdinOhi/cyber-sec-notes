---
title: Insecure Deserialization
aliases:
  - Unsafe Deserialization
  - Deserialization Attacks
tags:
  - application-security
  - deserialization
  - pickle
  - owasp
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Insecure Deserialization

> [!info]+ Key idea
>
> Deserialization turns stored or transmitted bytes back into program objects. Formats such as Python `pickle` and YAML's unsafe loader can execute code during that reconstruction, so feeding them attacker-controlled data is equivalent to running attacker code. Use data-only formats such as JSON, and sign data when you need tamper detection.

## What serialisation and deserialisation are

Serialisation (marshalling) converts an in-memory object into a byte stream or string that can be stored or sent over a network. Deserialisation is the reverse: rebuilding the object from that representation. Applications use it for caches, session stores, message queues, configuration files, and inter-service communication.

The security problem is that some serialisation formats are not just data descriptions; they are instructions for building objects. Python's `pickle` format can encode "call this function with these arguments" instructions. When `pickle.loads` reconstructs an object, it may call functions or methods specified in the stream, including a class's special methods such as `__reduce__` or `__setstate__`. If an attacker controls the bytes, they control those calls.

Insecure deserialisation is CWE-502 and has been part of OWASP Top 10 lists (A08:2021 Software and Data Integrity Failures includes it). Real exploits have led to remote code execution in large products, making it a high-severity issue.

> [!warning]+ Authorized-lab boundary
>
> The proof-of-concept below runs a harmless `echo` in an isolated local VM. It is for education only. Never deserialize data from an untrusted source in production, and never test against a system you do not own or have permission to assess. Use dummy data only.

> [!note]+ Relationship to other notes
>
> [[Cryptographic-Implementation]] explains HMAC signing, which helps detect tampering but does not make an unsafe format safe. [[API-Security-Fundamentals]] covers untrusted data from third parties (API10:2023). [[Input-Validation]] and [[Output-Encoding]] are general defences that do not fix an unsafe deserializer on their own.

---

## Level 1: why some formats are dangerous

A data-only format describes values: numbers, strings, lists, and dictionaries. JSON is the prime example. Parsing JSON cannot call arbitrary functions; it produces plain data.

An object format describes behaviour as well as state. Python `pickle` can encode references to classes and callables. When it rebuilds an object, it may import a module and invoke a function. That capability is what makes pickle convenient for Python-to-Python transfer and dangerous for anything crossing a trust boundary.

Java serialisation has an analogous problem with gadget chains, where classes already present on the classpath are combined to produce an effect such as command execution. The general lesson is format-independent: if a deserializer can instantiate arbitrary types or invoke callbacks, untrusted input is code execution.

## Level 2: the attack flow

```mermaid
flowchart TD
    A["Attacker crafts a serialized payload"] --> B["Bytes delivered to app: cookie, upload, queue"]
    B --> C{Vulnerable parser?}
    C -->|"pickle.loads / yaml.load unsafe"| D["Parser follows embedded instructions"]
    D --> E["Gadget code runs with app privileges"]
    C -->|"JSON + schema validation"| F["Parser produces inert data"]
    F --> G["App validates and uses the data"]
```

The branch at the parser is the whole story. Signing the bytes detects modification but, if an attacker can obtain a legitimately signed payload or the signing key leaks, the unsafe parser still executes code.

## Level 2: vulnerable and corrected examples

### Vulnerable: pickle from an untrusted source

```python
# VULNERABLE LAB EXAMPLE - never deserialize untrusted data with pickle
import pickle, os

class LabGadget:
    def __reduce__(self):
        # __reduce__ tells pickle what to call when rebuilding the object.
        return (os.system, ("echo INSECURE_DESERIALIZATION_LAB",))

# An attacker would supply these bytes through a cookie, upload, or message.
payload = pickle.dumps(LabGadget())
pickle.loads(payload)     # FLAW: executes os.system during reconstruction
```

Line by line:

- `LabGadget.__reduce__` returns a tuple of a callable (`os.system`) and its arguments. Pickle stores that instruction in the byte stream.
- `pickle.dumps(LabGadget())` serialises the object into those instruction bytes.
- `pickle.loads(payload)` replays the instructions, calling `os.system("echo INSECURE_DESERIALIZATION_LAB")`. In a real attack the command would be harmful; here it only prints a marker.
- Any attacker who can get their bytes into `loads` controls the callable and arguments.

Note that the danger is in `loads`, not in `dumps`. Creating the payload locally is harmless; feeding it to an unsuspecting application is the attack.

### Vulnerable: unsafe YAML loader

```python
# VULNERABLE LAB EXAMPLE
import yaml
yaml.load(untrusted_text, Loader=yaml.Loader)   # FLAW: can construct arbitrary objects
```

PyYAML's `yaml.Loader` and `yaml.UnsafeLoader` permit Python-specific tags that construct objects. Use `SafeLoader`:

```python
# CORRECTED - YAML as data only
import yaml
data = yaml.safe_load(untrusted_text)   # builds only plain dicts/lists/scalars
```

### Corrected: JSON plus validation

```python
# CORRECTED - data-only format with explicit validation
import json

def parse_profile(raw: str) -> dict:
    data = json.loads(raw)                      # JSON cannot execute code
    if not isinstance(data, dict):
        raise ValueError("expected an object")
    allowed = {"display_name", "timezone"}
    if set(data) - allowed:
        raise ValueError("unexpected fields")
    if not isinstance(data.get("display_name", ""), str):
        raise ValueError("bad display_name")
    return data
```

Why this is correct, line by line:

- `json.loads` produces only dictionaries, lists, strings, numbers, booleans, and null. There is no mechanism to call a function.
- The type check ensures the top-level value is an object rather than an array or scalar that the rest of the code does not expect.
- The allowlist of keys prevents unexpected fields from being processed (also relevant to mass assignment in [[API-Security-Fundamentals]]).
- The field-type check prevents type confusion later in the application.

### Corrected: signing for tamper detection

Sometimes you need to know that data was not modified, for example a stateless token. Sign it with an HMAC (see [[Cryptographic-Implementation]]) and verify before parsing:

```python
# CORRECTED - verify a signature before trusting stored data
import json, hmac, hashlib, base64

SECRET = b"lab-only-dummy-signing-key"

def sign(payload: bytes) -> str:
    mac = hmac.new(SECRET, payload, hashlib.sha256).digest()
    return base64.urlsafe_b64encode(payload + b"." + mac).decode()

def verify(token: str) -> dict:
    raw = base64.urlsafe_b64decode(token)
    body, supplied_mac = raw.rsplit(b".", 1)
    expected = hmac.new(SECRET, body, hashlib.sha256).digest()
    if not hmac.compare_digest(supplied_mac, expected):
        raise ValueError("signature mismatch")
    return json.loads(body)
```

- `sign` appends an HMAC over the serialized body and base64-encodes the result.
- `verify` splits the body and MAC, recomputes the HMAC, and compares in constant time with `hmac.compare_digest`.
- Only after verification does `json.loads` run. Because JSON is data-only, even a valid signature bypass does not yield code execution.
- The key is a dummy lab value; real keys belong in a secrets manager.

> [!important]+ Signing is not a deserialisation fix
>
> A signature proves integrity, not safety. If the signed bytes are fed to `pickle.loads`, and an attacker can obtain signed payloads (or steal the key), code execution returns. Use a data-only format first, then sign it.

## Level 3: attack surface and impact

Unsafe deserialisation can be reached through cookies, hidden form fields, uploaded files, message queue payloads, cache values, and inter-service RPC. The telltale signs in code are `pickle.loads`, `yaml.load` with a non-safe loader, Java `ObjectInputStream`, .NET `BinaryFormatter`, and PHP `unserialize` on external input.

Impact is typically remote code execution with the application's privileges, plus tampering with object state to bypass authorization or business logic. Denial of service is also possible through deeply nested structures that consume memory or CPU.

Mitigations in priority order:

1. Do not deserialize untrusted data into objects. Use JSON or another data-only format.
2. If object serialisation is unavoidable, use a format with type restrictions or a strict allowlist of permitted classes.
3. Sign data so unauthorised modification is detected, and keep signing keys secret.
4. Avoid generic types in caches and queues; store plain dictionaries instead.
5. Run services with least privilege so that code execution has limited reach.
6. Apply input size and nesting limits to prevent denial of service.

### Unsafe sinks in other languages

The principle is the same everywhere, but the API names differ:

| Language | Historically unsafe API | Safer choice |
|---|---|---|
| Python | `pickle.loads`, `yaml.load` with `Loader`/`UnsafeLoader` | `json.loads`, `yaml.safe_load` |
| Java | `ObjectInputStream.readObject`, some XML decoders | JSON or a library with a strict class allowlist |
| .NET | `BinaryFormatter`, `LosFormatter` | `System.Text.Json` with typed models |
| PHP | `unserialize()` on external input | `json_decode()` with validation |
| Ruby | `Marshal.load`, `YAML.load` | `JSON.parse`, `YAML.safe_load` |

When reviewing a codebase, grep for these API names and trace where their input comes from. A sink that only ever receives bytes your own process produced is acceptable; a sink reachable from a request, cookie, queue, or file upload is not. Note that the .NET `BinaryFormatter` is obsolete and should be removed even for internal data, because its risk is inherent to the format.

## Level 4: verifying the fix in the lab

1. Run the `pickle` proof of concept locally and confirm the marker string is printed, demonstrating the risk in isolation.
2. Feed the same bytes to the JSON-based parser and confirm it raises an error; JSON cannot express pickle instructions.
3. Tamper with one byte of a signed token and confirm `verify` raises `signature mismatch` before any parsing occurs.
4. Search the codebase with a SAST tool or grep for `pickle.loads`, `yaml.load`, `shell=True`, and `eval`; confirm no unsafe call handles external input. See [[Static-Application-Security-Testing]].
5. Configure the application to store session or cache data as JSON rather than pickle, and confirm old pickle-formatted entries are rejected or migrated.

## Level 5: advanced considerations

- Gadget chains. Exploits often combine harmless classes already present in dependencies into a chain with a dangerous effect. Removing one library may break a chain, but this is fragile; fix the parser instead.
- Language-specific formats. .NET's `BinaryFormatter` is obsolete and insecure; Java serialization has long-standing issues; PHP `unserialize` has a long exploit history. Prefer data-only interchange in every language.
- Schema validation. Combine JSON parsing with a schema validator (JSON Schema or Pydantic) so that only expected shapes reach business logic.
- Supply-chain angle. A compromised dependency can add a gadget class or alter a deserializer. Pin dependencies and review updates; see [[Supply-Chain-Security]] and [[Software-Bill-of-Materials]].
- Detection. Monitor for deserialization exceptions and unusual child-process creation from application servers; a spike in parse errors can indicate exploitation attempts ([[Logging-Security]], [[Endpoint-Telemetry]]).
- Migration. When replacing pickle-backed caches, plan a one-time invalidation so old entries are not parsed, and test that the new serialisation round-trips all legitimate data types.

---

## References

- [Deserialization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html) — OWASP Cheat Sheet Series. Accessed 2026-11-23.
- [OWASP Top 10: A08:2021 Software and Data Integrity Failures](https://owasp.org/Top10/A08_2021-Software_and_Data_Integrity_Failures/) — OWASP, 2021. Accessed 2026-11-23.
- [CWE-502: Deserialization of Untrusted Data](https://cwe.mitre.org/data/definitions/502.html) — MITRE, current version. Accessed 2026-11-23.
- [Python documentation: pickle — Python object serialization (warning)](https://docs.python.org/3/library/pickle.html) — Python Software Foundation, current version. Accessed 2026-11-23.
- [PyYAML documentation: yaml.load and safe_load](https://pyyaml.org/wiki/PyYAMLDocumentation) — PyYAML project, current version. Accessed 2026-11-23.
- [Java SE documentation: Object Serialization Specification](https://docs.oracle.com/en/java/javase/21/docs/specs/serialization/index.html) — Oracle, Java SE 21. Accessed 2026-11-23.
