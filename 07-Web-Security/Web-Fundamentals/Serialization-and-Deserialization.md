---
title: Serialization and Deserialization
aliases:
  - Serialization Security
  - Deserialization Security
tags:
  - web-security
  - web-fundamentals
  - architecture
  - parsing
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Serialization and Deserialization

> [!info]+ Key idea
>
> Serialization converts program objects into a format that can be stored or sent. Deserialization rebuilds objects from that format. Some formats can execute code or create unexpected objects during rebuild, so deserialization of untrusted data is a high-risk operation that should use simple, data-only formats.

## 1. Introduction and Fundamentals

Programs work with objects such as dictionaries, lists, and class instances. To send an object over a network or save it to disk, the program converts it into a byte or text sequence. This is serialization. To use the saved data later, the program reconstructs an object. This is deserialization.

Common formats include JSON (JavaScript Object Notation), XML (Extensible Markup Language), YAML (YAML Ain't Markup Language), and language-specific formats such as Python pickle. Each has different capabilities. A data-only format describes values. A rich format can describe object types, references, and even executable structures.

The security concern is straightforward. If a program rebuilds objects from data supplied by an attacker, and the rebuilding process can create arbitrary object types or call methods, the attacker may be able to trigger harmful behavior. This is insecure deserialization, and it appears as a distinct category in security guidance.

Key terms include serializer (code that converts objects to a format), parser (code that reads a format), object graph (a network of related objects), gadget (an existing class whose behavior can be abused during deserialization), and gadget chain (a sequence of gadgets that produces an effect such as command execution).

## 2. Formats and Their Risks

The following diagram classifies common formats by capability.

```mermaid
flowchart TD
  A["Serialization formats"] --> B["Data-only: JSON, basic YAML"]
  A --> C["Document: XML with schemas"]
  A --> D["Rich object: Python pickle, Java serialization"]
  B --> E["Low risk when parsed as data"]
  C --> F["Risk from entities and external references"]
  D --> G["High risk: can instantiate objects and call methods"]
```

In the diagram, data-only formats are safest because parsing produces plain values. Document formats add features such as external entities that can be abused. Rich object formats are the most dangerous because rebuilding an object can invoke behavior.

### 2.1 JSON

JSON represents numbers, strings, booleans, arrays, and objects. A JSON parser produces plain data structures. It does not normally construct application class instances, which makes it the safest common choice for untrusted input. The main risk in JSON is not the format itself but what the application does with parsed values, such as copying them into object fields without filtering.

### 2.2 XML

XML supports document type definitions and entities. An external entity can cause a parser to read a local file or make a network request, a vulnerability called XML External Entity, abbreviated XXE. Safe parsing requires disabling these features.

### 2.3 YAML

YAML is a human-readable configuration format. Some YAML loaders can construct arbitrary Python objects through special tags. Using the safe loader prevents this. The risk is entirely in the loader choice.

### 2.4 Language-Specific Object Formats

Python pickle and Java native serialization encode object types and can invoke methods during rebuild. They should never be used on untrusted data. A famous rule in the Python community is that pickle is a security hazard when data is not trusted.

## 3. Technical Internals

### 3.1 How Gadget Chains Work

A gadget is a class already present in the application or its libraries whose methods do something useful when invoked. An attacker crafts a serialized object that causes one gadget to call another, ending in an effect such as writing a file or running a command. The attacker does not need to inject code; they reuse code that is already there. This is why removing unused libraries reduces risk.

### 3.2 Type Confusion

Some parsers infer types from data. A value that looks like a number in one context and a string in another can be interpreted differently by different layers. An attacker exploits the disagreement to bypass a check. Consistent schemas reduce this risk.

### 3.3 Mass Assignment

Mass assignment occurs when a deserialized object's fields are copied directly into a database record. A client that includes an `is_admin` field may set it if the application copies all fields. The fix is an explicit allowlist of fields the client may set.

### 3.4 Parser Configuration

Safe parsers expose options. XML parsers can disable external entities. YAML loaders can be limited to safe constructors. JSON parsers can reject duplicate keys. These options must be set explicitly because library defaults sometimes favor compatibility over safety.

## 4. Security Analysis

### 4.1 Threat Model

The attacker controls serialized data sent to the application. They may upload a file, send a cookie, or post a request body that the application deserializes. The prerequisite is that the deserializer can create objects or invoke methods. The impact ranges from denial of service to remote code execution.

### 4.2 Root Cause

The root cause is treating data as instructions. A rich deserializer reconstructs program structures, so the input is effectively a program. When that input comes from an untrusted party, the application has handed over control.

### 4.3 Detection and Prevention

Detection includes scanning code for calls to unsafe loaders and monitoring for unusual object types during deserialization. Prevention uses data-only formats, safe loaders, schema validation, and strict type checks. Cookies and tokens should be opaque to the client rather than serialized objects.

## 5. Practical Implementation

### 5.1 The Danger of Python Pickle

The following example is intentionally vulnerable and must only be run in a lab.

```python
import pickle
import os

class Payload:
    def __reduce__(self):
        return (os.system, ("echo lab-marker",))

blob = pickle.dumps(Payload())
pickle.loads(blob)  # Vulnerable: executes the command during deserialization
```

Purpose: demonstrate that pickle can execute code while loading. `__reduce__` tells pickle which callable to invoke. `pickle.loads` runs it. Dependencies: Python 3 in an isolated lab. Expected behavior: the command runs locally. Security implication: never unpickle data from an untrusted source. Common error: assuming that validating a signature after unpickling is safe; the code runs during loading. Verification: run only in a disposable lab and confirm the marker appears.

The secure alternative uses JSON.

```python
import json

data = '{"name": "Ada", "age": 37}'
obj = json.loads(data)
print(obj["name"])
```

Purpose: parse the same kind of data with a data-only format. `json.loads` produces dictionaries and lists, never executable objects. Dependencies: Python 3. Expected output is the name. Verification: confirm that a pickle payload passed to `json.loads` raises an error.

### 5.2 Safe YAML in Flask

A Flask application may load configuration from a file. The vulnerable example uses the unsafe loader.

```python
import yaml
config = yaml.load(open("config.yml"), Loader=yaml.Loader)  # Vulnerable
```

The secure example uses a safe loader.

```python
import yaml
config = yaml.safe_load(open("config.yml"))
```

Purpose: show that a single loader argument changes risk. `yaml.Loader` can construct Python objects. `yaml.safe_load` restricts construction to basic types. Dependencies: Flask and PyYAML. Expected behavior: a malicious tag is rejected by the safe loader. Security implication: configuration files from users must use the safe loader. Common error: using `unsafe_load` in a helper shared with production code. Verification: submit a harmless tagged document and confirm rejection.

### 5.3 Safe XML Parsing in Python

```python
import defusedxml.ElementTree as ET

root = ET.fromstring(untrusted_xml)
```

Purpose: parse XML with external entities disabled. The `defusedxml` library is maintained for safe parsing. Standard library parsers may allow entity expansion unless configured. Dependencies: the `defusedxml` package. Expected behavior: an external entity reference does not read a local file. Security implication: XML from users should always use hardened parsers. Common error: assuming a framework parser is safe without checking its configuration. Verification: submit a document with an external entity and confirm it is rejected.

### 5.4 Preventing Mass Assignment in Django

```python
class ProfileForm(forms.ModelForm):
    class Meta:
        model = Profile
        fields = ["display_name", "bio"]
```

Purpose: expose only two editable fields. A `ModelForm` with an explicit `fields` list ignores any other values sent by the client. Dependencies: Django forms. Expected behavior: a request containing `is_admin` has no effect. Security implication: never use `fields = "__all__"` on a model with sensitive attributes. Common error: adding a field to the model later and forgetting the form is fine; forgetting to restrict a broad form is not. Verification: submit an extra field and confirm it is ignored.

## 6. Advanced Topics

### 6.1 Serialization in Messaging Systems

Queues and event buses carry serialized messages. Even internal queues can receive data from compromised services, so use data-only formats and schema validation. Versioned schemas allow evolution without ambiguous parsing.

### 6.2 Prototype Pollution

JavaScript objects inherit properties from a prototype. A parser that lets input write to `__proto__` can modify the prototype for all objects, a flaw called prototype pollution. Safe parsers reject such keys. This is a deserialization concern specific to JavaScript runtimes.

### 6.3 Signed Serialized Data

Signing serialized data protects integrity but not safety. If the serializer can execute code during loading, a valid signature from a compromised producer still leads to execution. Use data-only formats even when data is signed.

## 7. Common Mistakes and Misconceptions

Believing serialization is just formatting is wrong. Rich formats reconstruct behavior.

Assuming internal data is safe ignores compromised services and insider threats.

Using a safe format but copying all fields into a model reintroduces mass assignment.

Thinking a signature makes a dangerous parser safe is incorrect. Signing proves origin, not safety.

## 8. Worked Example: Choosing a Format

### 8.1 The Decision

An application needs to store a user preference object. Options are JSON, YAML with a safe loader, and pickle. The choice determines the attack surface.

| Option | Can execute on load | Schema support | Recommendation |
|---|---|---|---|
| JSON | No | Strong with schema validation | Preferred |
| YAML safe | No | Moderate | Acceptable for config |
| Pickle | Yes | None | Reject for untrusted data |

### 8.2 A Safe Storage Function

```python
import json

def save_preferences(path, prefs):
    allowed = {"theme", "language"}
    clean = {k: v for k, v in prefs.items() if k in allowed}
    with open(path, "w", encoding="utf-8") as handle:
        json.dump(clean, handle)

def load_preferences(path):
    with open(path, encoding="utf-8") as handle:
        return json.load(handle)
```

Purpose: persist only allowed fields using JSON. The dictionary comprehension filters keys. `json.dump` writes data only. Dependencies: Python 3. Expected behavior: unknown fields are dropped before storage. Security implication: the allowlist prevents a caller from persisting sensitive attributes. Common error: writing the full object and filtering only on read. Verification: pass a dictionary containing an extra key and confirm it is absent from the file.

### 8.3 Review Checklist

- Is the format data-only?
- Is the loader configured safely?
- Are unknown fields rejected or ignored explicitly?
- Is a schema applied before use?
- Is any rich parser isolated from untrusted input?

> [!warning+] Do not deserialize objects from cookies
>
> A cookie is controlled by the client. Store an opaque identifier and keep application state on the server.

## 9. Worked Example: Auditing a Flask Endpoint

### 9.1 The Endpoint Under Review

A Flask endpoint accepts a JSON body and a YAML configuration upload. The review checks both paths for deserialization risk.

```python
from flask import Flask, request, jsonify
import yaml

app = Flask(__name__)

@app.post("/import")
def import_data():
    doc = yaml.load(request.data, Loader=yaml.Loader)  # Vulnerable
    return jsonify(ok=True)
```

### 9.2 The Secure Version

```python
from flask import Flask, request, jsonify
import yaml

app = Flask(__name__)

@app.post("/import")
def import_data():
    try:
        doc = yaml.safe_load(request.data)
    except yaml.YAMLError:
        return jsonify(error="invalid document"), 400
    if not isinstance(doc, dict):
        return jsonify(error="expected mapping"), 400
    return jsonify(ok=True)
```

Purpose: replace the unsafe loader with a safe one and validate the result. `yaml.safe_load` constructs only basic types. The exception handler rejects malformed documents. The type check ensures the caller sent a mapping. Dependencies: Flask and PyYAML. Expected behavior: a tagged object document is rejected. Security implication: the safe loader removes the object-construction path that enables gadget chains. Common error: falling back to the unsafe loader when the safe one rejects a tag. Verification: upload a document containing a harmless Python tag and confirm rejection.

### 9.3 Audit Checklist

| Question | Why it matters |
|---|---|
| Which formats does the endpoint accept? | Rich formats increase risk |
| Which loader or parser is used? | Defaults may be unsafe |
| Can unknown fields reach the model? | Mass assignment risk |
| Is a schema applied? | Type confusion risk |
| Is data signed, and does that matter? | Signing does not make parsing safe |

### 9.4 Handling Legacy Data

Some systems must read old serialized records. Isolate the conversion in a separate tool that runs with minimal privileges and no network access. Convert the data to JSON, validate it, and store the result. Retire the legacy parser from the running application as soon as possible.

> [!warning]+ Never unpickle a value from a request
>
> A pickle stream is a program. Loading one from a client is equivalent to running code the client supplied.

### 9.5 Schema Versioning

Serialized data outlives the code that wrote it. A version field lets a reader choose the correct schema. Without one, a parser may interpret an old record with new rules and produce unexpected values.

```python
import json

def load_record(text):
    obj = json.loads(text)
    version = obj.get("version")
    if version == 1:
        return {"name": obj["name"]}
    if version == 2:
        return {"name": obj["profile"]["name"]}
    raise ValueError("unsupported version")
```

Purpose: select a parsing rule based on an explicit version. The function reads the JSON, inspects the version, and maps old and new shapes to one internal form. Dependencies: Python 3. Expected behavior: both shapes produce the same internal structure. Security implication: unknown versions fail closed instead of being guessed. Common error: defaulting to the newest schema for an unrecognized version. Verification: craft both shapes and confirm identical output.

Versioning also helps when a field is removed. Keeping a version field from the start costs little and avoids ambiguous parsing later, which is a common source of type confusion across services.

Dependency inventories are also part of deserialization safety, because gadget chains often rely on classes in installed libraries that the application never uses directly. Removing unused packages shrinks the set of available gadgets.

## 10. Summary

Serialization converts objects to a storable form, and deserialization rebuilds them. Data-only formats such as JSON are safest. XML and YAML need hardened configuration, while rich object formats such as pickle must never process untrusted data. Insecure deserialization exploits gadgets that already exist in the application. Mass assignment and prototype pollution are related problems caused by copying parsed data without allowlists.

## References

- [OWASP Deserialization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Python pickle documentation and warning](https://docs.python.org/3/library/pickle.html) — Python Software Foundation. Accessed 2026-11-26.
- [PyYAML documentation](https://pyyaml.org/wiki/PyYAMLDocumentation) — PyYAML contributors. Accessed 2026-11-26.
- [defusedxml documentation](https://defusedxml.readthedocs.io/en/latest/) — defusedxml contributors. Accessed 2026-11-26.
- [Django ModelForm documentation](https://docs.djangoproject.com/en/5.2/topics/forms/modelforms/) — Django Software Foundation. Accessed 2026-11-26.
