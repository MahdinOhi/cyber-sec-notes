---
title: YAML Deserialization
aliases:
  - YAML Deserialization Risks
  - Unsafe YAML Load
tags:
  - web-security
  - yaml
  - deserialization
  - vulnerability
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# YAML Deserialization

> [!info]+ Key idea
>
> YAML is a human-readable data format, but some loaders can construct language-specific objects through tags. A full YAML loader can therefore behave like an object deserializer. Use a safe loader that builds only plain data, and validate the resulting shape.

## 1. Fundamentals

### Definition

YAML Ain't Markup Language, abbreviated YAML, is a text format used for configuration and data exchange. A YAML document contains mappings, sequences, and scalar values. It also supports tags, which are annotations that tell a loader how to interpret a value.

An unsafe YAML loader resolves tags into language objects. In Python, `yaml.load` with a full loader can construct objects. In JavaScript, some YAML packages can resolve tagged values into classes. When the document comes from an untrusted source, that behavior is dangerous.

### Why YAML is confusing

YAML looks like plain data. Developers often assume it is as harmless as JSON. That assumption is wrong for loaders that support tags. The same text can be interpreted differently by different libraries. One library may return strings and dictionaries; another may construct objects.

### Simple illustrative example

A lab application reads a configuration file with a full YAML loader. A learner adds a harmless tag that names a built-in Python object and observes that the loader constructs it instead of returning text. The example is illustrative and local. No dangerous payload is used.

### Terminology

- Tag: an annotation such as `!!str` or a custom tag that guides interpretation.
- Scalar: a single value such as a string, number, or boolean.
- Mapping: a collection of key-value pairs.
- Safe loader: a loader that constructs only basic data types.
- Schema: a description of the allowed structure of a document.

### Importance

YAML deserialization is a specific case of insecure deserialization in OWASP Top 10 2025 A08 Software or Data Integrity Failures. YAML is common in configuration, continuous integration pipelines, and infrastructure definitions. Related notes include [[Insecure-Deserialization]], [[Pickle-Security-Risks]], and [[Secure-Parsing]].

## 2. Technical internals

### YAML document structure

A simple document is:

```yaml
theme: dark
language: en
limits:
  page_size: 20
  retries: 3
```

The loader turns this into nested dictionaries and lists. A safe loader stops there. A full loader also processes tags that request specific types.

### Tag resolution

Tags are written with `!!` for standard tags or `!` for custom tags. A full loader maintains a registry that maps tags to constructors. When a tag is encountered, the constructor runs. A custom constructor can call application code.

The security boundary is the tag registry. A safe loader uses a restricted registry that contains only basic types.

### Loader comparison

| Loader | Constructs | Suitable for untrusted input |
|---|---|---|
| Python `yaml.safe_load` | Basic data types only | Yes |
| Python `yaml.FullLoader` | More Python types | No |
| Python `yaml.UnsafeLoader` | Broad object construction | No |
| JavaScript YAML parse with default options | Varies by package | Only with restricted schema and options |

The table is a high-level summary. Check the current documentation of the library you use because defaults change.

### Trust boundary

```mermaid
flowchart TD
  A["YAML text from file request or pipeline"] --> B{"Which loader is used?"}
  B -->|Safe loader| C["Plain dictionaries and lists"]
  B -->|Full loader| D["Tag constructors build objects"]
  D --> E["Behavior may run during construction"]
  C --> F["Validate schema before use"]
```

The diagram shows that the loader choice decides whether the input can express behavior. Validation after a full loader is too late because construction already happened.

### Detection

Search for `yaml.load`, `load(` from YAML packages, `unsafeLoad`, and configuration readers that accept YAML. Check whether a safe loader is specified. Trace the document source.

## 3. Security analysis

### Threat model

The attacker can edit a YAML document that the application will load. The attacker wants the loader to construct a type or trigger behavior that changes application state.

### Attack surface

- Uploaded configuration files.
- Templates stored in repositories.
- Request bodies that accept YAML.
- Infrastructure and pipeline definitions.
- Inter-service messages using YAML.

### Root cause

The root cause is using a loader that resolves tags into objects across a trust boundary.

### Affected components

- YAML parsing libraries.
- Application code that loads configuration.
- Available classes and constructors in the process.
- Storage for configuration files.

### Prerequisites

1. Attacker-controlled YAML reaches a loader.
2. The loader resolves tags into objects.
3. Useful behavior exists in available constructors.
4. Loading happens with meaningful privileges.

### Mechanism

The attacker includes a tag that the loader resolves to a constructor. The constructor builds an object or runs behavior during parsing. The application then uses the result as if it were plain data.

### Impact

- Remote code execution in severe cases.
- Unauthorized object creation.
- Configuration manipulation.
- Denial of service through expensive parsing.

### Detection

Add a lint rule that forbids full or unsafe YAML loaders in request or file handling code. Log tags encountered during parsing where the library supports it. Alert on custom tags in production documents.

### Limitations

- A safe loader still needs schema validation. Valid YAML can be semantically wrong.
- Deny lists of tags are fragile because libraries add tags over time.
- YAML aliases can create deeply shared structures that are expensive to process; limit document size and depth.

## 4. Practical implementation

### Vulnerable Python YAML load

```python
# Lab only. Do not deploy.
import yaml

def load_config(text):
    return yaml.load(text, Loader=yaml.UnsafeLoader)
```

The call uses an unsafe loader. Any tag supported by that loader can construct objects.

Dependencies for the lab: Python 3.11 and PyYAML.

```bash
python -m venv .venv
.venv\Scripts\activate
pip install pyyaml
```

### Corrected Python YAML load

```python
# Lab-safe: safe loader plus explicit schema validation.
import yaml

ALLOWED_KEYS = {"theme", "language", "page_size"}

def load_config_safe(text):
    data = yaml.safe_load(text)
    if data is None:
        data = {}
    if not isinstance(data, dict):
        raise ValueError("Expected mapping")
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

`yaml.safe_load` builds only plain data. The explicit schema then restricts keys and value types. Dependencies are Python 3.11 and PyYAML.

### Corrected Django view

```python
# Lab-safe: accept YAML only from an authorized admin and validate it.
from django.http import HttpResponse, HttpResponseBadRequest

def upload_config(request):
    if not request.user.is_staff:
        return HttpResponseBadRequest("Not allowed")
    try:
        config = load_config_safe(request.body.decode("utf-8"))
    except (ValueError, UnicodeDecodeError, yaml.YAMLError):
        return HttpResponseBadRequest("Invalid configuration")
    save_config(config)
    return HttpResponse("saved")
```

The view restricts access, uses the safe loader, and catches parsing errors. Import `yaml` in the module for the exception class.

### Vulnerable Express.js concept

```javascript
// Lab only. Do not deploy.
const YAML = require("yaml");

app.post("/config", (req, res) => {
  const config = YAML.parse(req.body.text, { customTags: true });
  res.json(config);
});
```

Enabling custom tags allows the document to request special interpretation. Check the library version and options because defaults differ.

### Corrected Express.js example

```javascript
// Lab-safe: parse with restricted options and validate shape.
const YAML = require("yaml");

function parseConfig(text) {
  const data = YAML.parse(text);
  if (!data || typeof data !== "object" || Array.isArray(data)) {
    throw new Error("Expected mapping");
  }
  const allowed = new Set(["theme", "language", "page_size"]);
  if (Object.keys(data).some((key) => !allowed.has(key))) {
    throw new Error("Unexpected key");
  }
  if (data.theme !== undefined && !["light", "dark"].includes(data.theme)) {
    throw new Error("Invalid theme");
  }
  const size = data.page_size === undefined ? 20 : data.page_size;
  if (!Number.isInteger(size) || size < 1 || size > 100) {
    throw new Error("Invalid page size");
  }
  return data;
}
```

The safe version parses with default restricted behavior and validates the shape. Do not enable custom tags for untrusted input. Dependencies are Node.js 20 or later and the `yaml` package.

### Testing method

1. In the lab, create a harmless YAML document with an unexpected tag.
2. Load it with the vulnerable loader and observe that the result is not plain data.
3. Load it with the corrected loader and confirm rejection or plain-data interpretation.
4. Confirm that a valid document passes schema validation.
5. Label outputs as illustrative.

## 5. Advanced topics

### Configuration trust

Configuration often comes from a repository. Protect the repository with code review and branch protection. A configuration file that can be changed by an attacker is effectively code.

### Aliases and resource limits

YAML aliases can reference earlier nodes, creating large shared structures. A small document can expand into a large object graph during parsing. Limit document size, depth, and the number of aliases.

### Secure defaults

Set a project-wide rule that YAML parsing uses safe options. Wrap the parser in a shared helper so that application code cannot accidentally choose a full loader.

### Trade-offs

Safe loaders cannot restore custom types. If a pipeline needs custom objects, move that logic into explicit application code after parsing. The extra work keeps the format passive.

> [!note]+ Related notes
>
> General mechanism in [[Insecure-Deserialization]], Python in [[Pickle-Security-Risks]], Java in [[Java-Deserialization-Concepts]], XML in [[XML-External-Entity]], and parser rules in [[Secure-Parsing]].

### Worked configuration trace (illustrative)

The following lab document is harmless. It shows how a tag changes a loader's output.

```yaml
theme: dark
page_size: 20
```

A safe loader returns a dictionary with two values. A full loader also supports tags that request specific types. In a lab, a learner adds a tag naming a built-in type and observes that the result is no longer a plain string. The example uses no dangerous constructor.

```text
safe loader result:  {'theme': 'dark', 'page_size': 20}
full loader result:  includes a constructed object for the tagged value
```

The corrected Django view rejects the document because it contains an unexpected key or type before any application logic uses it.

### YAML features that need care

- Anchors and aliases let a document reference an earlier node. A small document can create a large shared structure.
- Merge keys combine mappings. Validation must consider the merged result.
- Multiple documents can be separated by `---`. A parser may read only the first or all of them.
- Tags can be standard or custom. Custom tag registries are the dangerous part.
- Scalar typing rules can turn `yes`, `no`, `on`, and `off` into booleans in some versions.

The last item is a common source of type confusion. A schema that expects a string may receive a boolean. Use explicit validation and quote strings in configuration that should remain strings.

### Safe loader discipline

Create one shared helper that calls `yaml.safe_load` and validates the result. Never call a full or unsafe loader in application code. Add a lint rule that flags those calls. When a third-party library parses YAML, check its loader choice and configuration. Wrap it if necessary.

### Limits and denial of service

Limit document size at the web server and in the application. Limit nesting depth and the number of aliases where the library supports it. A small YAML document can expand into a large structure through aliases. Reject documents that exceed the limits before validation.

### Common mistakes

- Assuming YAML is as safe as JSON.
- Using `yaml.load` without specifying a loader.
- Enabling custom tags in a parser used for user input.
- Validating only top-level keys and ignoring nested structures.
- Allowing multiple documents when the application expects one.
- Ignoring scalar typing differences between YAML versions.

### Defense summary

Use a safe loader, reject custom tags, validate a strict schema, and enforce size and depth limits. Prefer JSON for new APIs. Keep YAML for trusted configuration that is reviewed like code.

> [!note]+ Related notes
>
> General mechanism in [[Insecure-Deserialization]], Python in [[Pickle-Security-Risks]], XML in [[XML-External-Entity]], and parser rules in [[Secure-Parsing]].

### Scalar typing and its consequences

YAML parsers apply implicit typing rules to unquoted scalars. In some versions, the words yes, no, on, and off become booleans. A date-like string may become a date object. A leading zero may change how a number is read. A schema that expects a string can therefore receive a different type even though the document looks like plain text.

Quote strings in configuration when their type matters. In application code, validate the parsed type rather than assuming the textual form. A strict schema catches the mismatch before business logic runs. This is one reason JSON is often preferred for data interchange: its typing rules are smaller and more consistent.

### Anchors, aliases, and merge keys

An anchor names a node so that an alias can reference it later. This is useful for avoiding repetition. It also lets a small document create a large structure when aliases are nested. A merge key combines mappings and can produce a result that differs from what a simple key scan would see. Validate the final parsed structure, not the textual keys.

Limit document size and the number of aliases. Reject documents that exceed the limit before building the full structure. Where the library exposes an alias count or depth limit, set it explicitly.

### Multiple documents

A stream may contain several YAML documents separated by a marker. Some APIs return only the first document, while others return all of them. An attacker can place a benign document first and a different one later. Decide explicitly whether one document is allowed and reject streams that contain more. This removes an interpretation gap.

### Configuration as code

Treat YAML configuration as code. Store it in a repository with review and branch protection. Do not let an untrusted user edit it through a web form without validation. If a web form is required, map form fields to a fixed schema and generate YAML from the validated model. Never accept raw YAML text from a browser.

### Verification checklist

1. Confirm that every YAML call in the code base uses the safe helper.
2. Confirm that custom tags are disabled.
3. Confirm that size and depth limits are active.
4. Confirm that the schema rejects unknown keys.
5. Confirm that a document with an unexpected tag is rejected.
6. Confirm that a multi-document stream is rejected.

### Common mistakes revisited

- Choosing a loader because it handles more features.
- Assuming a tag that looks harmless is harmless in every library.
- Validating the text instead of the parsed structure.
- Allowing configuration edits without review.
- Forgetting that a dependency may load YAML internally.

### Historical background of YAML loaders

YAML was created as a human-friendly configuration format. Early libraries aimed to reconstruct native data types automatically, which was convenient for configuration files written by trusted administrators. Custom tags extended this to application objects. When web applications began accepting YAML from users, those conveniences became liabilities.

Library maintainers introduced safe loaders that construct only plain data. Application guidance now says to use a safe loader for any untrusted document. The distinction between safe and full loaders is a practical example of a broader rule: a parser should not be able to express behaviour when its input crosses a trust boundary.

### Worked lab exercise for a safe loader

A learner builds a local Django view that accepts a YAML configuration body. The vulnerable version uses a full loader. The learner submits a harmless document with a tag naming a built-in type and observes that the result is not plain text.

The view is migrated to a safe loader with a strict schema. The learner repeats the document and confirms rejection. The learner then submits a valid document with an unknown key and confirms rejection by the schema. A multi-document stream is rejected by an explicit check.

The exercise is repeated in Express.js with a restricted parser. All documents are harmless and the service runs only on localhost. The learner records the result for each case and labels output as illustrative.

### Operational guidance

Provide one YAML helper for the whole codebase. Configure it once with a safe loader, size and depth limits, and a schema. Add a lint rule that flags direct loader calls. Review third-party libraries that parse YAML internally and wrap them where possible.

Treat configuration repositories as code. Require review for changes and protect the main branch. A configuration file that can be edited without review is equivalent to code that can be edited without review. If a web form is needed for configuration, generate YAML from validated form fields rather than accepting raw text.

### Research and trade-offs

Research on YAML security emphasises loader choice and alias limits. A safe loader removes object construction. Alias limits remove a denial-of-service path. The trade-off is that rich configuration features are unavailable. For new APIs, JSON with a schema is simpler. YAML remains useful for trusted configuration that is reviewed like code.

### Threat model summary

The asset is application behaviour. The attacker controls a YAML document. The entry points are configuration uploads, request bodies, and pipeline files. The assumption that fails is that YAML is passive data.

The threat actor may be an external user or someone who can edit a configuration repository. The attacker's capability is choosing tags and structure. The impact depends on the loader and the constructors available in the process.

The defender's controls are safe loaders, strict schemas, alias and size limits, and rejection of multi-document streams. Configuration repositories are protected with review and branch protection.

Verification evidence includes tests with unexpected tags, unknown keys, nested aliases, and multiple documents. Confirm that each is rejected and that the shared helper is the only path to a YAML parser.

### Residual risk and review cadence

A dependency may load YAML with its own loader. Review the dependency tree on a fixed schedule and check each YAML consumer. Wrap any library that does not expose safe defaults.

Review configuration repositories for write access. A file that can be changed without review is equivalent to code that can be changed without review. Keep branch protection enabled and require approval for configuration changes.

## References

- [PyYAML documentation](https://pyyaml.org/wiki/PyYAMLDocumentation) — PyYAML contributors. Accessed 2026-11-26.
- [YAML 1.2 specification](https://yaml.org/spec/1.2.2/) — YAML.org. Accessed 2026-11-26.
- [CWE-502: Deserialization of Untrusted Data](https://cwe.mitre.org/data/definitions/502.html) — MITRE. Accessed 2026-11-26.
- [OWASP Deserialization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [yaml npm package documentation](https://www.npmjs.com/package/yaml) — Eemeli Aro and contributors. Accessed 2026-11-26.
- [Django request body documentation](https://docs.djangoproject.com/en/stable/ref/request-response/) — Django Software Foundation. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Deserialization](https://portswigger.net/web-security/deserialization) — PortSwigger. Accessed 2026-11-26.
- [MDN Web Docs: JSON versus YAML concepts](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON) — Mozilla. Accessed 2026-11-26.
