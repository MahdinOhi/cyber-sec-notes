---
title: XML External Entity
aliases:
  - XXE
  - XML External Entity Injection
tags:
  - web-security
  - xml
  - parser
  - vulnerability
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# XML External Entity

> [!info]+ Key idea
>
> XML External Entity, abbreviated XXE, happens when an XML parser resolves entity declarations that reference external resources. The parser then reads a local file or makes a network request on the attacker's behalf. The fix is to disable external entity and DTD processing in the parser configuration.

## 1. Fundamentals

### Definition

XML is a markup language for representing structured documents. A document type definition, abbreviated DTD, can declare entities. An entity is a named value that the parser substitutes where it appears. An external entity is defined by a reference to a resource outside the document, such as a file path or a URL.

XXE is a vulnerability where an application parses untrusted XML with a parser that resolves external entities. The parser reads the referenced resource during parsing. If the application returns parsed content, the resource may be disclosed.

### Why external entities exist

XML was designed for document exchange across organizations. External entities let a document include reusable definitions from another file. That feature was useful when documents were trusted. In web applications that accept XML from users, it is dangerous.

### Simple illustrative example

A lab application accepts an XML document and echoes a field. A learner includes a declaration that references a harmless local file in the lab. The parser resolves it and the file content appears in the response. This is illustrative and local. No real file outside the lab is accessed.

### Terminology

- Entity: a named value substituted by the parser.
- DTD: document type definition, a set of declarations that describe structure and entities.
- External entity: an entity whose value comes from an external resource.
- General entity: an entity referenced in document content.
- Parameter entity: an entity referenced inside a DTD.
- Parser: the component that reads XML and produces a data structure.

### Importance

XXE appears in the OWASP Top 10 2025 under A05 Injection and was A04 XML External Entities in 2017. It is part of API concerns when XML is accepted. Related notes include [[XML-Parser-Configuration]], [[Parser-Differential-Behavior]], and [[Secure-Parsing]].

> [!warning]+ Scope
>
> This note explains the mechanism and defense. It does not provide working payloads against real systems. All examples use a local mock service and dummy files.

## 2. Technical internals

### XML document with a DTD

A simplified structure is:

```text
<?xml version="1.0"?>
<!DOCTYPE root [
  <!ENTITY example "text">
]>
<root>&example;</root>
```

The DTD declares an entity named `example`. The reference `&example;` is replaced by its value. An external entity declaration adds a system identifier, which is a reference to a resource. When the parser resolves it, the resource is read.

### Parser resolution flow

```mermaid
flowchart TD
  A["Application receives XML text"] --> B["Parser reads DTD declarations"]
  B --> C{"External entity processing enabled?"}
  C -->|Yes| D["Parser opens referenced resource"]
  D --> E["Resource content substituted into document"]
  E --> F["Application echoes parsed value"]
  C -->|No| G["Parser rejects or ignores declaration"]
  G --> H["Application sees no external content"]
```

The diagram shows that the parser performs the resource access. Application code may never call a file operation itself. That is why XXE is easy to miss in a code review focused on file calls.

### General versus parameter entities

General entities appear in document content. Parameter entities appear inside the DTD. Some libraries disable general entity resolution but still process parameter entities. A secure configuration disables DTD processing entirely where possible, which closes both paths.

### Blind XXE

If the application does not echo parsed content, disclosure is not direct. A parser may still make a network request to an external resource. An attacker can observe that request through a service they control. This is called blind XXE. It reinforces the need to disable all external resolution, not only cases that return data.

### Entity expansion

A set of nested entities can expand into very large output. This is called an entity expansion attack or billion laughs. The defense is the same: disable DTD processing and limit document size and depth.

### Detection

Search for XML parser creation without secure settings. Look for functions that enable DTD loading or external entities. Check libraries in Express.js such as XML parsers for their default options. Trace where parsed values are returned to users.

## 3. Security analysis

### Threat model

The attacker controls an XML document. The parser resolves external references. The server has access to local files and network destinations. The attacker wants to read a local file or cause a request.

### Attack surface

- XML request bodies.
- SOAP and XML-RPC endpoints.
- XML file uploads.
- SAML assertion parsing.
- Configuration import features.

### Root cause

The root cause is enabling a parser feature that turns document data into filesystem or network actions.

### Affected components

- XML parsing libraries.
- Application code that echoes parsed values.
- Local filesystem and internal network.
- Upstream identity providers in the case of assertion parsing.

### Prerequisites

1. The application parses attacker-controlled XML.
2. The parser resolves external entities.
3. The server can access a resource of interest.
4. Either the result is returned or the attacker can observe the side effect.

### Mechanism

The attacker includes an entity declaration with an external reference. The parser fetches the resource and substitutes its content. The application then processes or returns the substituted value.

### Impact

- Disclosure of local files.
- Server-side request behavior similar to SSRF.
- Denial of service through entity expansion.
- Disclosure of configuration and credentials.
- In some environments, escalation through credential exposure.

### Detection

Add tests that submit a document with a harmless external declaration and assert that no local content appears. Monitor outbound requests from XML parsing processes. Review parser configuration in every service that accepts XML.

### Limitations

- Disabling external entities stops file and network access but may break legacy documents.
- Some parsers have subtle differences in which features they disable. Verify with version-specific documentation.
- JSON endpoints are not affected, but JSON parsers have their own issues covered in [[Parser-Differential-Behavior]].

## 4. Practical implementation

### Vulnerable Python XML parsing

```python
# Lab only. Do not deploy.
import xml.etree.ElementTree as ET

def parse_document(text):
    root = ET.fromstring(text)
    return root.text
```

Some Python XML components do not resolve external entities by default, but behavior varies across libraries and versions. Applications that use `lxml` or `xml.dom.minidom` with permissive settings can be vulnerable. Never rely on an assumed default.

### Corrected Python parsing with defusedxml

```python
# Lab-safe: use a hardened XML library.
from defusedxml.ElementTree import fromstring

def parse_document_safe(text):
    root = fromstring(text)
    return root.text
```

`defusedxml` disables dangerous features by default and rejects entity declarations that could cause external access. Dependencies are Python 3.11 and `defusedxml`.

```bash
python -m venv .venv
.venv\Scripts\activate
pip install defusedxml
```

### Corrected Python parsing with lxml options

```python
# Lab-safe: explicit lxml configuration.
from lxml import etree

PARSER = etree.XMLParser(
    resolve_entities=False,
    no_network=True,
    load_dtd=False,
    huge_tree=False,
)

def parse_with_lxml(text):
    root = etree.fromstring(text.encode("utf-8"), parser=PARSER)
    return "".join(root.itertext())
```

The parser disables entity resolution, network access, and DTD loading. `huge_tree=False` keeps depth and size limits active. Dependencies are Python 3.11 and `lxml`. Verify option names against the installed version.

### Corrected Django view

```python
# Lab-safe: parse untrusted XML with a hardened parser and limit size.
from django.http import HttpResponse, HttpResponseBadRequest

MAX_BYTES = 64 * 1024

def upload_xml(request):
    body = request.body
    if len(body) > MAX_BYTES:
        return HttpResponseBadRequest("Too large")
    try:
        value = parse_document_safe(body.decode("utf-8"))
    except Exception:
        return HttpResponseBadRequest("Invalid XML")
    return HttpResponse(value or "", content_type="text/plain")
```

The view limits size, uses the hardened parser, and returns plain text. Dependencies are Python 3.11 and Django.

### Vulnerable Express.js concept

```javascript
// Lab only. Do not deploy.
const parser = require("some-xml-parser");
app.post("/xml", (req, res) => {
  const result = parser.parse(req.body.xml, { allowEntities: true });
  res.json(result);
});
```

The package name is intentionally generic because options differ by library. Check the exact documentation for the parser you use. Enabling entity processing is the risk.

### Corrected Express.js example

```javascript
// Lab-safe: parser with entity processing disabled.
const { XMLParser } = require("fast-xml-parser");

const parser = new XMLParser({
  processEntities: false,
  ignoreAttributes: false,
  allowBooleanAttributes: false,
});

app.post("/xml-safe", (req, res) => {
  if (typeof req.body.xml !== "string" || req.body.xml.length > 65536) {
    return res.status(400).send("Invalid request");
  }
  const result = parser.parse(req.body.xml);
  res.json(result);
});
```

`processEntities: false` prevents entity substitution. Dependencies are Node.js 20 or later, Express, and `fast-xml-parser`. Verify the option name against the installed version.

### Testing method

1. In the lab, create a harmless XML document with a DTD entity that references a local dummy file.
2. Submit it to a permissive parser and observe whether content is substituted.
3. Submit it to the hardened parsers and confirm rejection or no substitution.
4. Label outputs as illustrative. Do not reference real files.

## 5. Advanced topics

### SAML and identity systems

Security Assertion Markup Language (SAML) uses XML for authentication assertions. Parsing SAML safely is critical. Use a maintained library with hardened defaults and keep it updated. An XXE flaw in an assertion parser can expose local files or trigger requests.

### Network isolation

Even with parser hardening, run XML processing with limited network access. An outbound proxy that denies unintended destinations reduces the value of blind XXE. This is defense in depth similar to SSRF egress filtering.

### Format choice

If XML is not required, prefer JSON. A data-only JSON parser cannot resolve external resources. If XML is required, document the secure configuration and enforce it in a shared helper.

### Trade-offs

Disabling DTD processing can break legitimate documents that use entities. For web APIs, that break is usually acceptable. If entities are needed, restrict them to a fixed internal set defined in code.

> [!note]+ Related notes
>
> Parser settings in [[XML-Parser-Configuration]], differentials in [[Parser-Differential-Behavior]], general deserialization in [[Insecure-Deserialization]], and overall rules in [[Secure-Parsing]].

### Worked parser trace (illustrative)

The following lab document contains a DTD with a harmless entity. No real file is read.

```text
<?xml version="1.0"?>
<!DOCTYPE root [
  <!ENTITY lab "lab value">
]>
<root>&lab;</root>
```

A permissive parser substitutes `lab value` into the text node. A hardened parser rejects the declaration or ignores the reference. The application sees plain text in the hardened case and nothing sensitive in either case.

```text
permissive result: root text contains "lab value"
hardened result:   document rejected before tree construction
```

The important observation is that the substitution happens inside the parser. Application code does not call a file operation. A code review that looks only for file calls will miss this sink.

### DTD and entity concepts

A DTD declares the structure of a document and can define entities. A general entity is referenced in content with `&name;`. A parameter entity is referenced inside the DTD with `%name;`. External entities use a system identifier that names a resource. Some parsers resolve those references automatically.

Disabling DTD processing removes all entity declarations, which is the simplest safe policy. If a document legitimately needs DTDs, use a restricted parser with external resolution and network access disabled. Keep entities to a fixed internal set defined in code.

### Blind and error-based disclosure

If a parsed value is not returned, direct disclosure fails. A parser may still fetch the external resource. An attacker who controls a destination can observe the request. This is blind XXE. Error messages can also leak content when a parser includes substituted text in an exception. Uniform error handling removes that channel.

### Entity expansion

Nested entities can expand exponentially. A small document can produce megabytes of text and exhaust memory. This is an entity expansion attack. The defense is to disable DTD processing and enforce document size and depth limits. A maintained hardened library such as `defusedxml` already limits expansion.

### Detection and verification

Add a lab test that submits a document with a DTD and asserts rejection. Add a test with a very small document that declares many nested entities and assert rejection by limits. Confirm that no outbound request occurs during parsing. Monitor parser error logs for entity-related messages.

### Common mistakes

- Relying on a library default without checking it.
- Disabling only general entities and leaving parameter entities active.
- Returning parser error text to the client.
- Parsing SAML or other identity documents with a generic permissive parser.
- Forgetting that an XML file upload is also an XXE surface.

### Defense summary

Use a hardened parser with DTD and external entity processing disabled, limit size and depth, handle errors uniformly, and prefer JSON where XML is not required. See [[XML-Parser-Configuration]] for the configuration pattern.

> [!note]+ Related notes
>
> Parser settings in [[XML-Parser-Configuration]], differentials in [[Parser-Differential-Behavior]], general deserialization in [[Insecure-Deserialization]], and overall rules in [[Secure-Parsing]].

### Parser behaviour across languages

A Python hardened parser and a JavaScript XML parser do not share configuration names. Some libraries resolve entities by default and others do not. A developer who moves between languages may carry an assumption that is false in the new environment. Treat every parser as a new component and verify its behaviour with a functional test.

The test should include a harmless DTD declaration, a reference to an external dummy resource, and an oversized nested structure. Assert that the parser rejects or ignores each. This test is more reliable than reading documentation because it uses the exact installed version.

### Identity and XML

Security Assertion Markup Language documents are XML and are parsed during authentication. A flaw in that parser can expose local files or trigger requests before authentication completes. Use a dedicated maintained library for identity documents. Keep it updated and review its configuration when it is upgraded. Isolate the parsing worker from sensitive filesystem paths.

### Blind channels in detail

A parser may make a request even when the application does not return the parsed value. The attacker can observe the request through a service they control. Timing differences can also reveal whether a local resource was read. The defense is not to hide the result but to prevent the parser from performing the action at all. Disable DTD processing and network access.

### Response handling

Never place raw parser output in an error message. Some parsers include substituted text in exceptions. A uniform error response removes this channel. Keep detailed errors in internal logs with a correlation identifier, and alert on messages that mention entity or DTD processing.

### Verification checklist

1. DTD processing is disabled for untrusted documents.
2. External entity resolution is disabled.
3. Network access is disabled in the parser.
4. Size and depth limits are active.
5. Errors are uniform.
6. Identity document parsing uses a dedicated hardened library.

### Common mistakes revisited

- Assuming a language is immune because one library is safe.
- Disabling only one class of entity.
- Returning parser error text to the client.
- Forgetting file uploads that contain XML.
- Skipping revalidation after a library upgrade.

### Historical background of XXE

XML was designed for document exchange where participants were trusted. Entity declarations allowed reusable content and external resources. When XML became a request format for web services, those features remained. Researchers showed that a document could cause a parser to read a local file or issue a request. Guidance then shifted to disabling DTD processing and external entity resolution.

Libraries responded in different ways. Some added hardened modes. Others introduced separate safe parsing packages. Application developers learned to configure parsers explicitly rather than relying on defaults. The current baseline is to reject DTD declarations for untrusted input and enforce size and depth limits.

### Worked lab exercise with a harmless document

A learner creates a local Django endpoint that parses XML with a hardened parser. A plain document is accepted. A document with a DTD declaration is rejected. A document with a large nested entity structure is rejected by limits. The learner records status codes and confirms that no outbound request was generated during parsing.

The learner then switches to a permissive parser in the lab and repeats the DTD case. The declaration is accepted and the entity is substituted. The learner restores the hardened parser. The Express.js version repeats the same cases with a restricted XML parser configuration. All documents are harmless and output is labelled illustrative.

### Operational guidance

Inventory every XML parser in the application and its dependencies. Confirm that each uses the hardened helper. Add a startup check where possible. Review identity document parsing with extra care because it happens before authentication is established. Keep parser libraries updated and rerun the security tests after each upgrade.

### Trade-offs

Disabling DTD processing breaks documents that rely on declarations. Provide a separate authenticated path for those documents and run it in an isolated worker. For new APIs, prefer JSON. The compatibility cost is real but bounded, while the risk of a permissive parser applies to every untrusted document.

### Threat model summary

The asset is local file confidentiality and network isolation. The attacker controls an XML document. The entry points are request bodies, uploads, and identity assertions. The assumption that fails is that a document cannot cause the parser to act.

The threat actor may be an unauthenticated user or a partner sending a document. The attacker's capability is declaring entities with external references. The impact is file disclosure, server-side requests, or resource exhaustion.

The defender's controls are disabled DTD processing, disabled external resolution, no network access in the parser, size and depth limits, and uniform errors. Identity documents use a dedicated hardened library.

Verification evidence includes lab tests with a harmless DTD document, an oversized structure, and a check that no outbound request occurred. Retain the results with the parser configuration record.

### Residual risk and review cadence

A new XML consumer may use a permissive parser added by a dependency. Review the code base and the dependency tree on a fixed schedule. Confirm that every parser call goes through the hardened helper.

Rerun the harmless DTD test after each library upgrade. Record the library version and the result. A change in behaviour is a regression that must be fixed before release.

## References

- [OWASP XML External Entity Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [CWE-611: Improper Restriction of XML External Entity Reference](https://cwe.mitre.org/data/definitions/611.html) — MITRE. Accessed 2026-11-26.
- [W3C XML 1.0 specification](https://www.w3.org/TR/xml/) — W3C. Accessed 2026-11-26.
- [defusedxml documentation](https://github.com/tiran/defusedxml) — defusedxml contributors. Accessed 2026-11-26.
- [lxml XMLParser documentation](https://lxml.de/api/lxml.etree.XMLParser-class.html) — lxml contributors. Accessed 2026-11-26.
- [fast-xml-parser documentation](https://github.com/NaturalIntelligence/fast-xml-parser) — fast-xml-parser contributors. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: XXE](https://portswigger.net/web-security/xxe) — PortSwigger. Accessed 2026-11-26.
- [OWASP Top 10 2025: A05 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. Accessed 2026-11-26.
