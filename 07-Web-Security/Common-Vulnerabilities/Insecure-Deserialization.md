---
title: Insecure Deserialization
aliases:
  - Deserialization Vulnerabilities
  - Unsafe Deserialization
tags:
  - web-security
  - deserialization
  - vulnerability
  - data-integrity
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Insecure Deserialization

> [!info]+ Key idea
>
> Deserialization rebuilds objects from stored or transmitted data. Insecure deserialization happens when an application rebuilds objects from data an attacker can change. Rebuilding an object can run code, so the attacker may influence program behavior. Safe designs use data-only formats and strict schemas.

## 1. Fundamentals

### Definition

Serialization is the process of turning an object into a byte stream or text so it can be stored or sent. Deserialization is the reverse process: turning that data back into an object. Many formats support deserialization, including Python pickle, Java object streams, and YAML tags.

Insecure deserialization, abbreviated sometimes as deserialization of untrusted data, occurs when the data source is not trusted. The rebuilt object can carry behavior. Some formats call functions or constructors while rebuilding. If the attacker controls the data, they can choose which behavior runs.

### Why deserialization exists

Applications need to move state across boundaries.

- Storing a session in a cookie or cache.
- Passing a job to a background worker.
- Saving a cache entry.
- Sending an object between microservices.
- Persisting application configuration.

A convenient format can preserve rich types such as dates, sets, and custom classes. That convenience is also the danger.

### Data-only versus object-aware formats

A data-only format represents values without behavior. JSON (JavaScript Object Notation) is the common example. An object-aware format can describe classes, functions, or constructors. Pickle and Java object serialization are examples.

The table below compares the two.

| Property | Data-only format such as JSON | Object-aware format such as pickle |
|---|---|---|
| Represents behavior | No | Yes |
| Typical payload | Numbers, strings, lists, objects | Objects with class references |
| Risk when attacker controlled | Low, with schema validation | High |
| Need for strict parsing | Yes | Yes, plus format restrictions |

### Simple illustrative example

A lab application stores a small Python object in a cookie using pickle. A learner changes the cookie and observes that the application errors while trying to rebuild an object. The error shows that the cookie is being treated as instructions, not merely data. This is illustrative and stays in the lab.

### Terminology

- Object: a value with state and behavior in an object-oriented language.
- Gadget: an existing class whose behavior can be misused during reconstruction.
- Gadget chain: a sequence of existing classes whose behaviors combine into a useful effect.
- Schema: a formal description of allowed data shape and types.
- Trust boundary: a point where data moves from one security domain to another.

### Importance

Insecure deserialization is part of the OWASP Top 10 2025 under A08 Software or Data Integrity Failures. In 2021 it was A08 Insecure Deserialization. The category name changed but the risk remains. It appears in API contexts as unsafe consumption of data. Related notes include [[Pickle-Security-Risks]], [[Java-Deserialization-Concepts]], and [[Secure-Parsing]].

> [!warning]+ Scope
>
> This note explains mechanisms and defenses. It does not provide working exploit chains. All examples use local lab data and harmless objects.

## 2. Technical internals

### Serialization and deserialization flow

```mermaid
flowchart TD
  A["Application object"] --> B["Serialize to bytes or text"]
  B --> C["Store or transmit through untrusted channel"]
  C --> D["Attacker may modify data"]
  D --> E["Deserialize into object"]
  E --> F["Object behavior may execute"]
  F --> G["Application continues with rebuilt state"]
```

The diagram shows where the attacker enters. The channel between storage and reconstruction is the trust boundary. If reconstruction can execute behavior, modifying the data influences execution.

### Reconstruction mechanisms

Object-aware formats commonly support:

- Class references that tell the parser which class to instantiate.
- Hook methods that run automatically when an object is rebuilt.
- Constructor calls with values taken from the data.
- Type metadata that determines how later bytes are interpreted.

These features allow rich state to be restored. They also allow an attacker to request classes that the application did not intend to build.

### Trust boundaries

- Network input such as cookies and request bodies.
- Message queues and background job payloads.
- Caches and databases shared with other systems.
- Files uploaded by users.
- Configuration files edited by administrators.

Any of these can carry serialized data. A security review should inventory where object-aware formats cross boundaries.

### Detection of format use

Look for calls such as `pickle.loads`, `yaml.load` without a safe loader, Java `readObject`, and similar functions. Trace the data back to its source. If the source can be influenced by a user, treat it as a sink.

### Limitations of type checks

Checking that input is a string or a dictionary is not enough. An object-aware format can encode complex structures inside a string. The format itself must be restricted or replaced.

## 3. Security analysis

### Threat model

The attacker can modify serialized data. The application reconstructs objects from it. The attacker wants to influence behavior during reconstruction or after it.

### Attack surface

- Session storage that uses object serialization.
- Job queues with serialized tasks.
- Cache entries shared across tenants.
- Configuration or template files that use rich formats.
- Inter-service messages.

### Root cause

The root cause is treating serialized data as passive information when the chosen format allows it to express behavior.

### Affected components

- Serialization libraries.
- Application reconstruction code.
- Classes available in the process, including library classes.
- Data stores and transport channels.

### Prerequisites

1. The application deserializes data from an untrusted source.
2. The format supports behavior or object construction.
3. The process contains classes whose behavior is useful to an attacker.
4. Reconstruction happens with meaningful privileges.

### Mechanism

The attacker crafts data that requests a class or hook. The parser rebuilds that object and runs its behavior. The behavior changes application state or triggers further actions. In some languages, chains of existing classes can be combined to produce powerful effects. This note does not describe specific chains.

### Impact

- Remote code execution in severe cases.
- Authentication bypass through tampered session objects.
- Privilege escalation through modified role data.
- Denial of service through expensive reconstruction.
- Data integrity loss when stored objects change silently.

### Detection

Inventory serialization calls. Log reconstruction failures with the data source but not the raw payload, which may contain secrets. Alert on unexpected class names during reconstruction. Use dependency scanning to find libraries with known deserialization issues.

### Limitations

- Replacing an object format with JSON reduces risk but does not remove logic flaws.
- Integrity protection such as a signature prevents tampering only if the signing key is safe.
- A trusted internal queue can become untrusted if another service is compromised.

## 4. Practical implementation

### Vulnerable Python example

```python
# Lab only. Do not deploy.
import pickle
from typing import Any

def load_state(blob: bytes) -> Any:
    return pickle.loads(blob)
```

The function rebuilds any object described by the bytes. A caller who controls the bytes controls what is constructed.

### Corrected Python example with JSON schema

```python
# Lab-safe: data-only format with explicit shape validation.
import json
from typing import Any

ALLOWED_KEYS = {"theme", "language", "page_size"}

def load_state_safe(text: str) -> dict:
    data = json.loads(text)
    if not isinstance(data, dict):
        raise ValueError("Expected object")
    if set(data) - ALLOWED_KEYS:
        raise ValueError("Unexpected key")
    theme = data.get("theme", "light")
    language = data.get("language", "en")
    page_size = data.get("page_size", 20)
    if theme not in {"light", "dark"}:
        raise ValueError("Invalid theme")
    if language not in {"en", "fr", "es"}:
        raise ValueError("Invalid language")
    if not isinstance(page_size, int) or not 1 <= page_size <= 100:
        raise ValueError("Invalid page size")
    return {"theme": theme, "language": language, "page_size": page_size}
```

The corrected function uses JSON, which expresses only data, and validates every allowed key and value. Dependencies are Python 3.11 standard library. The same pattern applies to Django views and Express handlers.

### Corrected Django example with signed session data

```python
# Lab-safe: Django signing for small state values.
from django.core.signing import BadSignature, loads, dumps

def write_state(value):
    return dumps({"theme": value})

def read_state(token, fallback="light"):
    try:
        data = loads(token)
    except BadSignature:
        return fallback
    if not isinstance(data, dict) or data.get("theme") not in {"light", "dark"}:
        return fallback
    return data["theme"]
```

Django's signing module uses a keyed hash so tampering is detected. It still carries only simple data. Dependencies are Python 3.11 and Django with a secret key configured.

### Corrected Express.js example

```javascript
// Lab-safe: JSON with strict shape validation.
function parseState(text) {
  let data;
  try {
    data = JSON.parse(text);
  } catch {
    throw new Error("Invalid JSON");
  }
  if (!data || typeof data !== "object" || Array.isArray(data)) {
    throw new Error("Expected object");
  }
  const allowed = new Set(["theme", "language"]);
  if (Object.keys(data).some((key) => !allowed.has(key))) {
    throw new Error("Unexpected key");
  }
  if (data.theme !== undefined && !["light", "dark"].includes(data.theme)) {
    throw new Error("Invalid theme");
  }
  return data;
}
```

The JavaScript version enforces a strict shape. Dependencies are Node.js 20 or later. For stronger guarantees, use a schema validation library with a defined schema.

### Testing method

1. Create a lab payload that changes a harmless field in the serialized state.
2. Submit it to the vulnerable loader and observe that the state changes without validation.
3. Submit the equivalent change to the corrected loader and confirm rejection or clamping.
4. Confirm that a corrupted signature is rejected in the Django example.
5. Label all outputs as illustrative.

## 5. Advanced topics

### Integrity versus safety

A cryptographic signature prevents modification but does not make a rich format safe. If a trusted producer can be tricked into serializing a dangerous object, a signed payload still carries it. Use both integrity protection and data-only formats.

### Cross-language services

A service written in one language may send serialized objects to another. This is a common source of object-aware format use. Replace the protocol with JSON or protocol buffers with an explicit schema.

### Allowlisting classes

Some runtimes support an allowlist of classes permitted during reconstruction. This is a useful mitigation when a rich format cannot be removed. It must be maintained as code changes. See [[Java-Deserialization-Concepts]] and [[YAML-Deserialization]] for format-specific guidance.

### Secure development

Add a policy that untrusted data crosses boundaries only through data-only formats. Add a build check that flags imports of object-aware deserialization modules in request-handling code. Review background job formats with the same rigor as HTTP input.

> [!note]+ Related notes
>
> Python specifics in [[Pickle-Security-Risks]], Java in [[Java-Deserialization-Concepts]], YAML in [[YAML-Deserialization]], parser rules in [[Secure-Parsing]], and integrity failures in [[Type-Confusion]].

### Worked state trace (illustrative)

The following lab trace shows a preference object moving through storage and back. No dangerous object is used.

```text
original in memory: Preference(theme="dark")
serialized form:    <format-specific bytes or text>
stored in:          cookie or cache shared with the client
rebuilt on request: Preference(theme="dark")
```

In the vulnerable version, the stored form is under attacker control. Reconstruction can produce a different object or trigger behavior before the application inspects the result. The check happens too late.

```text
attacker changes stored form
reconstruction runs before validation
application receives an object it did not expect
```

In the corrected version, the stored form is JSON with a signature. The signature is checked before parsing, and the parsed value is a dictionary with known keys.

```text
verify signature -> parse JSON -> validate keys -> use plain values
```

### Format comparison in more detail

| Format | Expresses behavior | Typical use | Risk with untrusted data |
|---|---|---|---|
| JSON | No | Web APIs | Low with schema validation |
| XML with DTD | Yes through entities | Documents | High without hardening |
| YAML with tags | Yes | Configuration | High with full loaders |
| Python pickle | Yes | Python object persistence | High |
| Java object stream | Yes | Java object persistence | High |
| Protocol buffers | No | Internal services | Low with schema |

The table is a guide, not a guarantee. Any format can be misused by application logic after parsing. The distinction is whether parsing itself can run behavior.

### Trust boundaries in practice

List every place serialized data rests. Cookies are visible to clients. Browser storage is visible to scripts. Caches may be shared with other services. Message queues may accept producers from several teams. Files may be uploaded. Each location has a different trust level. A format that is acceptable inside one process may be unsafe in any of these locations.

A useful exercise is to draw the path of a serialized object from producer to consumer and mark every point where another principal can write. If any point is marked, treat the stream as untrusted at reconstruction.

### Detection and verification

Add a test that changes one byte of a serialized value and confirms the application rejects it. Add a test that submits a value from another user and confirms it cannot be used. Review logs for reconstruction failures that mention unexpected class names. Verify that the signing key is managed correctly and rotated when exposed.

### Common mistakes

- Signing a rich format and assuming the format is now safe.
- Validating after reconstruction instead of before.
- Using a safe loader in one service and a full loader in another.
- Treating an internal queue as trusted forever.
- Ignoring model files and other data formats that use object serialization.

### Defense summary

Replace object-aware formats with data-only formats across boundaries. Validate with a schema and strict types. Add integrity protection for values that must survive a client round trip. Keep rich serialization inside a single trusted process. See [[Secure-Parsing]] for the shared pattern.

> [!note]+ Related notes
>
> Python specifics in [[Pickle-Security-Risks]], Java in [[Java-Deserialization-Concepts]], YAML in [[YAML-Deserialization]], and parser rules in [[Secure-Parsing]].

### Historical background of deserialization flaws

Object serialization was designed for distributed systems that needed to move rich objects between processes. Early frameworks made it convenient to store sessions and job payloads by serializing objects directly. Security reviews later showed that the receiving process was effectively executing a program supplied by the sender. A series of high-impact findings across multiple languages established deserialization of untrusted data as a major class.

The industry response had two parts. Format libraries added safer modes that restrict which classes can be reconstructed. Application designers moved toward data-only formats with schemas. Both responses remain relevant. A filter is useful when a legacy format cannot be removed immediately, while a data-only format removes the behaviour problem at its source.

The OWASP Top 10 2021 had a dedicated Insecure Deserialization category. The 2025 release places the risk under Software or Data Integrity Failures. This reflects the broader realization that the problem is integrity of data crossing a boundary, not only the mechanics of a particular format.

### Worked lab exercise for format migration

A learner builds a local Django endpoint that stores user preferences using a rich format, then migrates it to signed JSON. The first version writes an object to a cookie. The learner modifies the encoded value in an intercepting proxy and observes that the application reconstructs a changed value without complaint.

The second version signs a JSON string. The learner repeats the modification and observes signature failure. The application falls back to a safe default. The learner then adds a schema check that rejects unknown keys and wrong types, and confirms that a structurally valid but semantically wrong document is also rejected.

The exercise is repeated in Express.js with a JSON body and a validation library. All values are local and harmless. The learner records which layer stopped each attempt: signature, schema, or type check. This shows that each layer contributes a distinct control.

### Operational guidance for existing systems

Inventory every format that crosses a trust boundary. Include cookies, caches, queues, files, and inter-service messages. For each entry, record the format, the producer, the consumers, and the trust level of the channel. Mark any channel where an external party can write. Those entries need remediation first.

Migration should be incremental. Add a filter or signature check as an immediate guard, then replace the format, then remove the guard code. Measure progress by counting remaining rich-format call sites. Report the count in security reviews so that migration does not stall quietly.

### Research and trade-offs

Research in this area has shown that restricting classes is helpful but fragile, because a class that is harmless today may gain a dangerous behaviour in a future library version. The durable fix is a format that cannot express behaviour. The cost is explicit conversion code between typed objects and data. That cost is usually small compared with the risk of a reconstruction flaw.

### Threat model summary

The asset is application integrity. The attacker controls serialized bytes at a trust boundary. The entry points are cookies, caches, queues, files, and inter-service messages. The assumption that fails is that a stored value is the same value the application wrote.

The threat actor may be an external user, a compromised internal service, or a user of a shared cache. The attacker's capability is modification of the data, not necessarily direct code execution. The impact depends on which classes are available during reconstruction and what privileges the process holds.

The defender's controls are format choice, integrity protection, schema validation, and class allowlisting. The residual risk is a legacy rich format that cannot be removed. That risk should be documented with an owner and a migration date rather than accepted silently.

Verification evidence includes an inventory of deserialization call sites, a list of data sources for each, and a lab test showing that modified data is rejected. Retain this evidence with the release notes so that a future change cannot undo the protection without a visible signal.

### Residual risk and review cadence

The residual risk is legacy rich-format data that still crosses a boundary. Give each remaining case an owner and a migration date. A permanent exception should be treated as a accepted risk with a documented reason.

Review the inventory of serialization formats at each release. Add a build check that flags a new rich-format import in request handling code. This makes it harder for a convenient shortcut to reappear.

## References

- [OWASP Deserialization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10 2025: A08 Software or Data Integrity Failures](https://owasp.org/Top10/2025/A08_2025-Software_or_Data_Integrity_Failures/) — OWASP. Accessed 2026-11-26.
- [CWE-502: Deserialization of Untrusted Data](https://cwe.mitre.org/data/definitions/502.html) — MITRE. Accessed 2026-11-26.
- [Python pickle documentation](https://docs.python.org/3/library/pickle.html) — Python Software Foundation. Accessed 2026-11-26.
- [Django signing documentation](https://docs.djangoproject.com/en/stable/topics/signing/) — Django Software Foundation. Accessed 2026-11-26.
- [MDN Web Docs: JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON) — Mozilla. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Deserialization](https://portswigger.net/web-security/deserialization) — PortSwigger. Accessed 2026-11-26.
- [Node.js JSON documentation](https://nodejs.org/api/globals.html#json) — Node.js contributors. Accessed 2026-11-26.
