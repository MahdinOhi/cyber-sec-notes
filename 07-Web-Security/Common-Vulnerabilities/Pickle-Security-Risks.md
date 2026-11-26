---
title: Pickle Security Risks
aliases:
  - Python Pickle Security
  - pickle.loads Risks
tags:
  - web-security
  - python
  - deserialization
  - vulnerability
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Pickle Security Risks

> [!info]+ Key idea
>
> Python pickle is a powerful serialization format that can reconstruct arbitrary Python objects. Loading a pickle from an untrusted source is unsafe because reconstruction can execute behavior. Use JSON or another data-only format for anything that crosses a trust boundary.

## 1. Fundamentals

### Definition

Pickle is a Python module that serializes and deserializes Python object structures. `pickle.dump` writes an object to a stream. `pickle.load` and `pickle.loads` read it back. The format includes opcodes (instructions in a small virtual machine) that tell the unpickler how to build objects.

The security warning in the official Python documentation is direct: pickle is not secure. Never unpickle data from an untrusted source.

### Why pickle is dangerous

A pickle stream can reference a class by name and call it with arguments taken from the stream. It can also call helper functions during reconstruction. This means the data is not passive. It is a program for the pickle virtual machine.

If an attacker controls the bytes, they can request classes that exist in the process. The effect depends on which classes and functions are available. This is the general idea behind gadget chains described in [[Insecure-Deserialization]]. This note does not provide working payloads.

### Where pickle appears in web applications

- Session storage in custom frameworks.
- Cached objects in Redis or Memcached.
- Background job payloads.
- Machine learning model files.
- Configuration files written by tools.
- Cookie values in older applications.

### Simple illustrative example

A lab application stores a user preference object in a cookie using pickle. A learner modifies a byte in the cookie and observes that the application fails to reconstruct it. The failure demonstrates that the cookie is executed as instructions rather than parsed as data. This is illustrative and local.

### Terminology

- Opcode: a single instruction in the pickle virtual machine.
- Reduce: a pickle operation that calls a callable with arguments during reconstruction.
- Unpickler: the component that interprets pickle opcodes.
- Trusted producer: a process under your control that wrote the data.

### Importance

Pickle risk is a specific case of insecure deserialization, part of OWASP Top 10 2025 A08 Software or Data Integrity Failures. Related notes include [[Insecure-Deserialization]], [[YAML-Deserialization]], and [[Secure-Parsing]].

> [!warning]+ Authorized scope only
>
> Do not craft or test pickle payloads against systems you do not own. All exercises here use harmless local data.

## 2. Technical internals

### Pickle protocol structure

A pickle stream is a sequence of opcodes. Common operations include pushing a value onto a stack, building a list or dictionary, and referencing a global object by module and name. The unpickler maintains a stack and a memo table while processing opcodes.

The global reference operation is the security-sensitive part. It names a module and a class or function. The unpickler imports that name and places the object on the stack. A later operation can call it.

### Reconstruction behavior

When an object is rebuilt, Python may call methods such as `__setstate__` or `__reduce_ex__`. These methods can run application code. The pickle does not need to contain source code; it only needs to point at code that already exists in the process.

### Trust boundary placement

```mermaid
flowchart TD
  A["Object in trusted process"] --> B["pickle.dumps"]
  B --> C["Bytes stored in cookie cache or queue"]
  C --> D{"Can an attacker change the bytes?"}
  D -->|No| E["Risk is limited to producer integrity"]
  D -->|Yes| F["pickle.loads reconstructs attacker chosen objects"]
  F --> G["Behavior during reconstruction"]
```

The diagram shows that the danger begins when the storage channel is writable by someone else. A pickle in a private in-memory cache is different from a pickle in a client cookie.

### Alternatives

- JSON for simple data with a schema.
- MessagePack or protocol buffers for compact typed data without behavior.
- Django's signing module for small signed values.
- Database rows for structured application state.

### Detection

Search source for `pickle.loads`, `pickle.load`, `cPickle`, `dill.loads`, `shelve`, and `joblib.load`. Trace each call back to the data source. If the source is a request, a shared cache, or a file, treat it as untrusted.

## 3. Security analysis

### Threat model

The attacker can modify bytes that will be passed to pickle. The process has many importable modules. The attacker wants to influence reconstruction behavior.

### Attack surface

- Cookies and hidden form fields.
- Shared caches and queues.
- Uploaded model or data files.
- Files on shared storage.

### Root cause

The root cause is using a format whose data expresses behavior across a boundary the attacker can influence.

### Affected components

- Python processes that call pickle.
- Importable modules in the environment.
- Shared storage channels.
- Worker processes.

### Prerequisites

1. Attacker-controlled bytes reach `pickle.loads` or an equivalent.
2. Useful classes or functions exist in the process.
3. Reconstruction happens with meaningful privileges.

### Mechanism

The attacker supplies opcodes that reference existing callables. The unpickler imports them and calls them during reconstruction. The effect depends on the available code. This note does not detail payload construction.

### Impact

- Remote code execution in severe cases.
- Arbitrary state changes in reconstructed objects.
- Authentication bypass through modified session data.
- Denial of service through expensive reconstruction.

### Detection

Add logging around unpickling operations that records the source of the data and the classes requested. Alert on class names outside an expected set. Review dependency use of pickle in third-party packages.

### Limitations

- Restricting pickle with a custom `Unpickler.find_class` allowlist helps but is easy to misconfigure.
- Signing a pickle prevents tampering only while the signing key remains secret.
- Data-only formats remove the behavior problem but require explicit type handling.

## 4. Practical implementation

### Vulnerable Django cookie state

```python
# Lab only. Do not deploy.
import pickle
import base64
from django.http import HttpResponse

def load_preference(request):
    raw = request.COOKIES.get("prefs", "")
    data = base64.b64decode(raw)
    state = pickle.loads(data)
    return HttpResponse(str(state))
```

The view decodes a client cookie and unpickles it. The client controls the bytes.

### Corrected Django cookie state

```python
# Lab-safe: signed JSON with strict validation.
import json
import base64
from django.core.signing import Signer, BadSignature
from django.http import HttpResponse, HttpResponseBadRequest

signer = Signer()

def make_cookie(state):
    text = json.dumps(state, separators=(",", ":"), sort_keys=True)
    return signer.sign(text)

def load_preference_safe(request):
    token = request.COOKIES.get("prefs", "")
    try:
        text = signer.unsign(token)
    except BadSignature:
        return HttpResponseBadRequest("Invalid signature")
    try:
        state = json.loads(text)
    except ValueError:
        return HttpResponseBadRequest("Invalid data")
    theme = state.get("theme") if isinstance(state, dict) else None
    if theme not in {"light", "dark"}:
        return HttpResponseBadRequest("Invalid theme")
    return HttpResponse(theme)
```

The corrected view signs a JSON string and verifies the signature before parsing. Dependencies are Python 3.11 and Django. The signing key must be kept secret.

### Vulnerable raw Python job loader

```python
# Lab only. Do not deploy.
import pickle

def run_job(blob):
    job = pickle.loads(blob)
    return job.execute()
```

### Corrected raw Python job loader

```python
# Lab-safe: explicit job type and parameters from JSON.
import json

JOB_TYPES = {"resize", "index", "notify"}

def run_job_safe(text):
    data = json.loads(text)
    if not isinstance(data, dict):
        raise ValueError("Invalid job")
    kind = data.get("type")
    params = data.get("params", {})
    if kind not in JOB_TYPES or not isinstance(params, dict):
        raise ValueError("Invalid job")
    return dispatch(kind, params)
```

The corrected loader accepts only known job types and a dictionary of parameters. It never reconstructs an executable object from the payload.

### Corrected Express.js analogue

```javascript
// Lab-safe: JSON job description with fixed handlers.
const HANDLERS = new Set(["resize", "index", "notify"]);

function parseJob(text) {
  const data = JSON.parse(text);
  if (!data || typeof data !== "object") throw new Error("Invalid job");
  if (!HANDLERS.has(data.type)) throw new Error("Unknown job type");
  if (!data.params || typeof data.params !== "object") {
    throw new Error("Invalid parameters");
  }
  return data;
}
```

The JavaScript version follows the same pattern. Dependencies are Node.js 20 or later.

### Testing method

1. In the lab, create a preference object and store it with the vulnerable pickle view.
2. Modify a harmless field in the encoded value and observe that the application reconstructs the changed state.
3. Submit the modified value to the corrected view and confirm rejection because the signature fails.
4. Confirm that valid signed values work.
5. Label outputs as illustrative.

## 5. Advanced topics

### Model files

Machine learning frameworks sometimes load model files with pickle-like mechanisms. Load models only from trusted publishers, verify a checksum or signature, and store them in a read-only location. Treat a model file as executable content.

### Restricted unpicklers

A subclass of `pickle.Unpickler` can override class resolution with an allowlist. This is a mitigation when a legacy format cannot be migrated. Keep the allowlist minimal and review it whenever dependencies change.

### Cache separation

Separate caches that hold serialized objects from caches accessible to untrusted processes. Use different credentials and network policies. Assume that any shared cache is hostile.

### Trade-offs

Migrating from pickle to JSON may require explicit conversion of dates and custom types. That work is worth it because it converts behavior-bearing data into passive data.

> [!note]+ Related notes
>
> General mechanism in [[Insecure-Deserialization]], Java in [[Java-Deserialization-Concepts]], YAML in [[YAML-Deserialization]], and parser hardening in [[Secure-Parsing]].

### Worked cookie trace (illustrative)

The following lab trace shows how a preference cookie changes hands. No dangerous payload is used.

```text
set-cookie: prefs=gASV...lab-encoded-object
```

The browser stores the value and returns it on the next request. The application decodes and unpickles it. From the application's view, the cookie is just a string it wrote earlier. From a security view, the cookie is a channel that any client can modify.

```text
modified cookie -> base64 decode -> pickle reconstruction -> object created
```

A corrected flow checks a signature first.

```text
modified cookie -> signature check fails -> fallback value used
```

### Protocol details worth knowing

A pickle stream is a sequence of opcodes interpreted by a small virtual machine. The machine has a stack and a memo table. Opcodes push values, build containers, and reference global objects. The global reference opcode is the one that makes pickle powerful and dangerous. It names a module and a class or function; the unpickler imports that name during reconstruction.

The `pickletools` module can disassemble a pickle stream into readable opcodes. Use it in a lab to inspect a harmless pickle and understand which operations occur. This is a learning aid, not a payload tool.

### Where pickle appears unexpectedly

- Machine learning model files often use pickle internally.
- Some caching libraries pickle values before storing them.
- Job queues may pickle task objects.
- Older applications may pickle session state.
- Scientific data formats may embed pickled objects.

Each case needs a trust decision. A model file downloaded from the internet should be treated as executable content. A cache that only your process writes is lower risk, but a shared cache is not.

### Restricted unpickling as a migration step

When a legacy format cannot be replaced immediately, subclass `pickle.Unpickler` and override the class resolution method with an allowlist. Reject every class not on the list. Log rejected names. Keep the list minimal and review it on each dependency update. This is a mitigation, not a permanent design, because the allowlist itself can contain a class that later proves dangerous.

### Detection and testing

Search for pickle calls in request handling and background jobs. Add a test that stores a preference, modifies the encoded value, and confirms the corrected loader rejects it. Confirm that valid signed values still work. Review logs for reconstruction errors that reference unexpected class names.

### Common mistakes

- Believing base64 encoding provides protection. It only changes representation.
- Using pickle for cookie state because it is convenient.
- Loading model files from untrusted publishers without verification.
- Assuming a private cache is safe when other services can write to it.
- Keeping a broad class allowlist after migration to a restricted unpickler.

### Defense summary

Use JSON or a signed data-only value for anything crossing a boundary. Keep pickle inside a single trusted process. For legacy formats, add integrity checks and a strict class allowlist, then plan a migration.

> [!note]+ Related notes
>
> General mechanism in [[Insecure-Deserialization]], Java in [[Java-Deserialization-Concepts]], YAML in [[YAML-Deserialization]], and parser hardening in [[Secure-Parsing]].

### Understanding the risk without payloads

A pickle stream describes operations. The unpickler performs them. This is the whole security story. The operations may create simple values or may reference classes available in the process. The attacker does not need to know the application source if useful classes exist in common libraries.

The defensive conclusion does not depend on the payload details. If the attacker can change the stream, the application is executing a program the attacker supplied. Remove that ability or replace the format.

### Safe alternatives in practice

For small state values, use signed JSON. For structured application state, use a database row. For typed messages between services, use protocol buffers or a JSON schema with validation. For caches, store plain dictionaries and lists rather than custom objects. For model files, load only from a verified publisher and treat the file as executable content.

### Handling legacy data

A migration may need to read old pickles. Limit this to a one-time conversion job that runs in an isolated environment with no network access and no production credentials. Convert data to JSON and never store pickles again. Delete the old conversion code after the migration completes. A permanent pickle reader is a permanent risk.

### Detection in dependencies

Search the dependency tree for packages that call pickle on network input. Check session stores, cache clients, and machine learning frameworks. A library that pickles its own internal state is safe only if an attacker cannot supply that state. Review the data source, not just the presence of the call.

### Verification checklist

1. No request field reaches a pickle load.
2. No cookie or header contains a pickle stream.
3. Model files come from a verified source.
4. Shared caches are inaccessible to untrusted writers.
5. Legacy conversion code is removed after migration.
6. Tests confirm that modified signed values are rejected.

### Common mistakes revisited

- Treating encoding or encryption as a security boundary by itself.
- Believing an internal queue is permanently trusted.
- Keeping a broad class allowlist after migration.
- Loading a model file because it came from a familiar hostname.
- Using pickle for convenience in a new feature.

### Historical background of pickle guidance

Python's pickle module was designed to preserve rich Python objects across processes. Its documentation has warned for many years that it is not secure against malicious data. Despite that warning, pickle appeared in cookies, caches, job queues, and model files because it was convenient. A series of public findings across Python applications established that a pickle stream should be treated as executable content.

The response followed two paths. Libraries added restricted unpicklers that can reject classes outside an allowlist. Application teams moved to JSON and signed values for data that crosses a boundary. The second path is the durable one because it changes the format rather than filtering its behaviour.

Machine learning created a new wave of exposure when model files were shared widely. A model file that uses pickle is effectively code from its publisher. Treat downloads from model repositories with the same care as executable installers.

### Worked lab exercise for cookie migration

A learner builds a local Django view that stores a preference object in a cookie using pickle. The learner decodes the cookie in a local script and confirms that it describes an object. The learner changes a harmless byte and observes that the application reconstructs the changed value.

The view is then migrated to signed JSON. The learner repeats the modification and observes signature failure. The application falls back to a default. The learner adds a schema check and confirms that a signed document with an unknown key is also rejected.

The exercise is repeated in Express.js with a JSON body and a signature helper. All values are local and harmless. The learner records which layer stopped each attempt and labels all output as illustrative.

### Operational guidance

Inventory pickle use across the codebase and dependencies. Mark each call site with the source of the data. Internal-only uses in a single process are lower risk. Anything that touches a network channel, a shared cache, or a file needs remediation. Track the count of remaining call sites so that migration progress is visible.

For model files, verify a checksum or signature from the publisher and store the file in a read-only location. Run loading in a worker without production credentials where possible. This limits the effect if a model file proves malicious.

### Research and trade-offs

Research on object-aware formats shows that class allowlists are helpful but difficult to maintain as dependencies change. The reliable fix is a data-only format. The cost is explicit conversion of dates and custom types. That cost is modest and pays for itself by removing an entire class of reconstruction behaviour.

### Residual risk and review cadence

A restricted unpickler and a signature both reduce risk, but neither makes a rich format passive. The residual risk is a class on the allowlist that gains dangerous behaviour in a future library version, or a signing key that leaks. Review the allowlist and the key management on a fixed schedule.

Track the number of remaining pickle calls in production code. The target is zero for anything that crosses a boundary. Report the count at each security review so that migration progress is visible and a new call cannot be added quietly.

### Final note

The official Python guidance is clear: pickle is not secure against malicious data. Treat the format as executable content and keep it inside a trusted process. Where a boundary exists, use a data-only format with a signature and a schema. The lab exercise shows both behaviours directly and gives evidence that the migration removes the risk rather than hiding it.

## References

- [Python pickle documentation](https://docs.python.org/3/library/pickle.html) — Python Software Foundation. Accessed 2026-11-26.
- [CWE-502: Deserialization of Untrusted Data](https://cwe.mitre.org/data/definitions/502.html) — MITRE. Accessed 2026-11-26.
- [OWASP Deserialization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django signing documentation](https://docs.djangoproject.com/en/stable/topics/signing/) — Django Software Foundation. Accessed 2026-11-26.
- [Python json documentation](https://docs.python.org/3/library/json.html) — Python Software Foundation. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Deserialization](https://portswigger.net/web-security/deserialization) — PortSwigger. Accessed 2026-11-26.
- [Python pickletools documentation](https://docs.python.org/3/library/pickletools.html) — Python Software Foundation. Accessed 2026-11-26.
- [MDN Web Docs: JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON) — Mozilla. Accessed 2026-11-26.
