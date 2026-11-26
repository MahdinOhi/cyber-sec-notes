---
title: Java Deserialization Concepts
aliases:
  - Java Deserialization
  - Java Object Stream Security
tags:
  - web-security
  - java
  - deserialization
  - concept
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Java Deserialization Concepts

> [!info]+ Key idea
>
> Java native serialization rebuilds objects from a binary stream that names classes and restores fields. Reading that stream is risky because reconstruction can invoke behavior. The concept is best understood as a trust problem: the stream describes objects, and the runtime builds whatever it is told to build.

## 1. Fundamentals

### Definition

Java serialization converts an object into a byte stream. Deserialization converts the stream back into objects. The core application programming interfaces are `java.io.Serializable`, `ObjectOutputStream` for writing, and `ObjectInputStream` for reading. The method `readObject` performs reconstruction.

The stream records class names, field names, and values. When the runtime reads it, it loads the named classes and recreates objects. If a class defines custom read behavior, that behavior runs during reconstruction. This is the source of the security problem.

### Why Java serialization is risky

A serialized stream is not passive data. It is a description of objects to construct. An attacker who can change the stream can request different classes. The runtime will try to build them. Existing classes in the application or its libraries can then be combined to produce effects the developer never intended.

This note explains the mechanism at a conceptual level. It does not provide exploit chains, gadget details, or payloads against real systems.

### Where it appears

- Session data stored in a cookie or database.
- Java message service messages.
- Remote method invocation style protocols.
- Cached objects in distributed caches.
- Application server session replication.
- Legacy enterprise integrations.

### Simple illustrative model

A local mock service holds a JSON-like record with a `type` field and a `value` field. A Python function reads the `type` and constructs a matching object. If the type is not restricted, a caller can name any available class. A corrected function allows only two known types. This model captures the essence of Java deserialization without using Java code or real payloads.

### Terminology

- Serializable: a marker interface indicating a class can be written to a stream.
- Serial version identifier: a version number used to check compatibility during reconstruction.
- Read object method: a class-specific hook that runs during reconstruction.
- Gadget: a class whose behavior can be misused when reconstructed.
- Filter: a runtime mechanism that limits which classes may be deserialized.

### Importance

Java deserialization is a classic case of OWASP Top 10 2025 A08 Software or Data Integrity Failures. It was A08 Insecure Deserialization in 2021. Related notes include [[Insecure-Deserialization]], [[Pickle-Security-Risks]], and [[Secure-Parsing]].

## 2. Technical internals

### Object stream structure at a high level

A Java object stream contains:

- A stream header and version.
- Class descriptors with class names and field descriptions.
- Field values for each object.
- References to previously seen objects.

The class descriptor is the security-critical part. It tells the runtime which class to load. Field values then populate the new instance.

### Reconstruction steps

1. The runtime reads a class descriptor.
2. It loads and initializes the named class.
3. It allocates an instance without calling a normal constructor in many cases.
4. It restores field values from the stream.
5. It calls any custom read hook defined by the class.

Step 5 can execute application code. Step 2 can trigger class initialization. Both happen before the application checks the resulting object.

### Trust boundary

```mermaid
flowchart TD
  A["Trusted producer writes object stream"] --> B["Stream stored in cookie cache or queue"]
  B --> C{"Can attacker modify stream?"}
  C -->|No| D["Reconstruction is controlled by producer"]
  C -->|Yes| E["Runtime reads attacker chosen class descriptors"]
  E --> F["Class initialization and read hooks may execute"]
  F --> G["Object returned to application"]
```

The diagram shows that the dangerous point is the boundary between storage and reconstruction. The runtime trusts the class descriptors in the stream.

### Runtime filters

Modern Java runtimes support a deserialization filter that can accept or reject classes before reconstruction. A filter is a practical mitigation when native serialization cannot be removed immediately. The filter should use an allowlist of exact classes rather than a deny list.

### Detection

Search for `ObjectInputStream`, `readObject`, `readUnshared`, and libraries that wrap them. Trace the stream source. If the source can be influenced by a user or another service, treat it as untrusted.

## 3. Security analysis

### Threat model

The attacker controls a byte stream that the application will deserialize. The application classpath contains many classes, including third-party libraries. The attacker wants to influence reconstruction behavior.

### Attack surface

- Session and cache storage.
- Message queues.
- Inter-service protocols that use native serialization.
- Uploaded files that are parsed as serialized objects.

### Root cause

The root cause is letting a data stream select classes and invoke reconstruction behavior across a trust boundary.

### Affected components

- Java runtime deserialization facilities.
- Application and library classes.
- Shared storage and message channels.
- Application server configuration.

### Prerequisites

1. Untrusted bytes reach a deserialization call.
2. The runtime permits class loading during reconstruction.
3. Useful behavior exists in available classes.
4. Reconstruction runs with meaningful privileges.

### Mechanism

The attacker selects class descriptors that cause the runtime to build objects with behavior. The runtime loads those classes and runs reconstruction hooks. Effects depend on the classes available. Detailed chains are out of scope.

### Impact

- Remote code execution in severe cases.
- Authentication or authorization state tampering.
- Denial of service through expensive reconstruction.
- Data integrity loss.

### Detection

Enable deserialization logging where the runtime supports it. Alert on class names outside the expected set. Inventory all uses of native serialization and track a migration plan to data-only formats.

### Limitations

- A filter that allows too many classes is nearly as risky as no filter.
- Removing native serialization can break legacy integrations.
- Signing a stream protects integrity but does not make the format safe if the signer can be influenced.

## 4. Practical implementation

### Conceptual vulnerable model in Python

```python
# Lab-only model of unrestricted type selection. Not Java code.
import importlib

def rebuild(record):
    module_name, class_name = record["type"].rsplit(".", 1)
    module = importlib.import_module(module_name)
    cls = getattr(module, class_name)
    return cls(**record.get("value", {}))
```

The model imports whatever class the record names. It represents the essential risk of a class-selecting format. It is not an exploit and operates only on local data.

### Corrected model with an allowlist

```python
# Lab-safe model: only known types may be constructed.
class Preference:
    def __init__(self, theme):
        self.theme = theme

class Counter:
    def __init__(self, start):
        self.start = start

BUILDERS = {
    "Preference": lambda value: Preference(value.get("theme", "light")),
    "Counter": lambda value: Counter(int(value.get("start", 0))),
}

def rebuild_safe(record):
    if not isinstance(record, dict):
        raise ValueError("Invalid record")
    kind = record.get("type")
    value = record.get("value", {})
    if kind not in BUILDERS or not isinstance(value, dict):
        raise ValueError("Type not allowed")
    return BUILDERS[kind](value)
```

The corrected model maps known names to explicit builder functions. No dynamic import occurs. Dependencies are Python 3.11 standard library. This pattern mirrors what a Java deserialization filter achieves conceptually.

### Vulnerable Django endpoint concept

```python
# Lab only. Do not deploy.
from django.http import HttpResponse
import json

def accept_job(request):
    record = json.loads(request.body)
    # In a Java service this record would be a native object stream.
    job = rebuild(json.loads(record["state"]))
    return HttpResponse(type(job).__name__)
```

### Corrected Django endpoint

```python
# Lab-safe: strict schema and allowlisted builder.
from django.http import HttpResponse, HttpResponseBadRequest
import json

def accept_job_safe(request):
    try:
        record = json.loads(request.body)
    except ValueError:
        return HttpResponseBadRequest("Invalid JSON")
    if not isinstance(record, dict) or "state" not in record:
        return HttpResponseBadRequest("Missing state")
    try:
        state = json.loads(record["state"]) if isinstance(record["state"], str) else record["state"]
        job = rebuild_safe(state)
    except (ValueError, TypeError):
        return HttpResponseBadRequest("Invalid state")
    return HttpResponse(type(job).__name__)
```

The corrected view validates structure and uses the allowlisted builder. Dependencies are Python 3.11 and Django.

### Express.js equivalent

```javascript
// Lab-safe: data-only job record with fixed handlers.
function buildJob(record) {
  if (!record || typeof record !== "object") throw new Error("Invalid record");
  const builders = {
    Preference: (v) => ({ theme: v.theme === "dark" ? "dark" : "light" }),
    Counter: (v) => ({ start: Number(v.start) || 0 }),
  };
  const build = builders[record.type];
  if (!build) throw new Error("Type not allowed");
  return build(record.value || {});
}
```

The JavaScript version uses a fixed map. Dependencies are Node.js 20 or later.

### Testing method

1. In the lab, send a record naming `Preference` through the vulnerable and corrected models.
2. Confirm both build the object.
3. Send a record naming an unexpected type and confirm the vulnerable model attempts to import it while the corrected model rejects it.
4. Label outputs as illustrative. No Java runtime or real target is used.

## 5. Advanced topics

### Migration strategy

Inventory native serialization use. Replace externally reachable streams with JSON first. Then replace internal message formats. Leave native serialization only inside a single trusted process where it never crosses a boundary.

### Filter design

A runtime filter should allow only a small set of domain classes and reject everything else by default. Log rejected class names for review. Review the filter whenever a dependency is added.

### Secure coding policy

Add a rule that no class implementing native serialization may be reconstructed from request data. Enforce it with a code review checklist and a static analysis rule.

### Trade-offs

Native serialization preserves rich object graphs with little code. Data-only formats require explicit conversion. The extra work buys a format that cannot express behavior, which is the decisive security benefit.

> [!note]+ Related notes
>
> General mechanism in [[Insecure-Deserialization]], Python in [[Pickle-Security-Risks]], YAML in [[YAML-Deserialization]], and parser hardening in [[Secure-Parsing]].

### Worked object-stream model (illustrative)

The following trace uses the Python model from the implementation section. It represents the idea of a class-selecting stream without Java code.

```text
record: {"type":"Preference","value":{"theme":"dark"}}
unrestricted model: imports the named class and constructs it
corrected model: looks up an approved builder and constructs a fixed type
```

The unrestricted model treats the `type` field as an instruction. The corrected model treats it as a key into a fixed table. That single change is the essence of a deserialization filter.

```text
record: {"type":"UnknownClass","value":{}}
unrestricted model: attempts to resolve an unknown class
corrected model: rejects with "Type not allowed"
```

A real Java object stream carries class descriptors rather than JSON strings, but the trust decision is the same. The runtime should not accept a class chosen by an untrusted party.

### Serial version identifiers

A serializable class has a version number used to check compatibility. A mismatch causes reconstruction to fail. This is an availability mechanism, not a security control. An attacker who can modify a stream can also change a version field. Do not treat a version check as authorization.

### What filters can and cannot do

A runtime filter can accept or reject classes before reconstruction. It works at the right moment, because class selection happens early. A good filter uses an exact allowlist and rejects everything else. It also limits depth, array length, references, and stream bytes.

A filter cannot make a rich format passive. If an allowed class has a constructor with side effects, reconstruction still runs those effects. Keep the allowlist to simple data carriers. Review it whenever a dependency is added.

### Migration example in an architecture

1. Inventory every endpoint or queue that receives native serialization.
2. Replace external streams with JSON schemas first.
3. Add a filter to the remaining internal streams as a temporary guard.
4. Replace internal streams with schema-driven formats.
5. Remove native serialization from the codebase where possible.

This sequence reduces exposure early and avoids a long period with no protection.

### Detection and testing

Search for native deserialization entry points. Confirm that a filter is configured on each. Add a test that submits an unexpected class name in a lab-only stream model and confirms rejection. Review third-party libraries that may deserialize internally, such as session stores and cache clients.

### Common mistakes

- Assuming the runtime is secure by default in all versions.
- Using a deny list of known dangerous classes.
- Allowing broad package prefixes in a filter.
- Treating a serial version check as a security boundary.
- Forgetting that a filter must be configured per stream, not once globally in some runtimes.

### Defense summary

Keep native serialization inside a trusted process. Add a strict class allowlist wherever a stream crosses a boundary. Migrate to data-only formats with explicit schemas. See [[Secure-Parsing]] for the shared design.

> [!note]+ Related notes
>
> General mechanism in [[Insecure-Deserialization]], Python in [[Pickle-Security-Risks]], YAML in [[YAML-Deserialization]], and parser rules in [[Secure-Parsing]].

### Object graph reconstruction

A native object stream can describe a graph rather than a single value. Objects may reference other objects, and cycles are possible. The runtime uses a reference table to rebuild the graph. This is useful for preserving shared state but adds complexity to validation. A filter must consider every object in the graph, not only the root.

Depth and reference limits reduce the risk of a stream that consumes excessive memory. A well-designed filter caps both. It also caps the total byte length and the number of array elements. These limits are availability controls that also reduce the space in which an attacker can search for useful combinations.

### Why class availability matters

The effect of deserialization depends on which classes are present in the process. A minimal service with few dependencies has a smaller surface than a large application server with dozens of libraries. Reducing dependencies is therefore a security measure. Remove unused libraries from the classpath and keep the runtime image small.

### Trust boundaries in an enterprise

- A web tier that stores sessions in a shared cache must treat the cache as untrusted.
- A message consumer must treat messages as untrusted even when the producer is internal.
- A service that accepts files from partners must treat those files as untrusted.
- A monitoring agent that reads configuration may treat a local file as trusted only if other users cannot write it.

Mark each boundary in an architecture diagram. For each marked boundary, require a data-only format or a strict filter.

### Migration measurement

Track the number of native deserialization call sites over time. The target is zero for any stream that crosses a boundary. Report the count in security reviews. A rising count indicates a new feature bypassing the policy. A falling count shows that migration is working.

### Verification checklist

1. Every deserialization call has an identified data source.
2. External sources use data-only formats.
3. Remaining native streams use strict class allowlists.
4. Filters cap depth, references, and stream size.
5. A lab model confirms that unexpected classes are rejected.
6. Unused dependencies are removed from the runtime image.

### Common mistakes revisited

- Relying on a default filter that allows broad packages.
- Treating a serial version check as authorization.
- Assuming internal messages are trusted forever.
- Allowing a library to deserialize on behalf of the application without review.
- Leaving conversion code in production after migration.

### Historical background of Java object streams

Java object serialization was designed to move object graphs between JVMs. It was convenient for session replication and distributed caching. Security researchers later showed that a stream could name classes that the runtime would load and reconstruct. Existing library classes could be combined to produce effects the application never intended.

The response was a runtime filter mechanism that lets an application reject classes before reconstruction. Guidance also moved toward data-only formats for anything crossing a boundary. The 2021 OWASP Top 10 listed insecure deserialization as a category. The 2025 release places the risk under software or data integrity failures.

### Worked lab model exercise

A learner uses the Python model from this note to explore class selection without a Java runtime. A local record names a harmless type and the unrestricted model constructs it. A record naming an unknown type is rejected by the corrected model. The learner adds a second allowed type and confirms that the allowlist must be updated for the change to work.

The learner then builds a Django view that accepts a JSON job description and passes it through the corrected builder. A job with an unexpected type is rejected. The Express.js version uses a fixed handler map. All records are local and output is labelled illustrative. No Java payload is created.

### Operational guidance

Inventory native serialization use and mark each data source. External sources should move to data-only formats. Remaining internal streams should use strict filters with exact class allowlists. Cap stream size, depth, references, and array length. Remove unused libraries from the runtime image to reduce the set of available classes.

Track the number of remaining native deserialization call sites and report it in security reviews. A rising count indicates a new feature bypassing the policy. A falling count shows migration progress.

### Trade-offs

Filters are a useful bridge but require maintenance as dependencies change. Data-only formats need explicit conversion code. The cost is modest compared with the risk of class selection by an untrusted party. For new services, choose a schema-driven format from the start.

### Residual risk and review cadence

A class allowlist must change when dependencies change. That is its weakness. Assign an owner to the filter and review it on each dependency upgrade. Remove classes that are no longer needed rather than leaving them permitted by default.

Report the count of native deserialization call sites at each review. The target is zero for streams that cross a boundary. A stable or falling count is evidence that migration is working; a rising count means a new feature bypassed the policy.

### Final note

The essential question is who chooses the class. If the answer is the sender of the stream, the runtime is acting on untrusted instructions. Move that choice into application code with a fixed map, or replace the format. The Python model in this note illustrates the decision without requiring a Java payload or a target system.

## References

- [Oracle Java SE documentation: Serialization](https://docs.oracle.com/javase/8/docs/technotes/guides/serialization/) — Oracle. Accessed 2026-11-26.
- [JEP 290: Filter Incoming Serialization Data](https://openjdk.org/jeps/290) — OpenJDK. Accessed 2026-11-26.
- [CWE-502: Deserialization of Untrusted Data](https://cwe.mitre.org/data/definitions/502.html) — MITRE. Accessed 2026-11-26.
- [OWASP Deserialization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Deserialization](https://portswigger.net/web-security/deserialization) — PortSwigger. Accessed 2026-11-26.
- [Python importlib documentation](https://docs.python.org/3/library/importlib.html) — Python Software Foundation. Accessed 2026-11-26.
- [Django request body documentation](https://docs.djangoproject.com/en/stable/ref/request-response/) — Django Software Foundation. Accessed 2026-11-26.
- [MDN Web Docs: JSON.parse](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse) — Mozilla. Accessed 2026-11-26.
