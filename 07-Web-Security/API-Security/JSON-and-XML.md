---
title: JSON and XML
aliases:
  - JavaScript Object Notation
  - Extensible Markup Language
tags:
  - web-security
  - api
  - serialization
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# JSON and XML

> [!info]+ Key idea
>
> JSON and XML are the two most common formats for API data. JSON is compact and maps directly to objects in most languages. XML is verbose but supports schemas, namespaces, and mixed content. Each format has parsing risks. JSON risks include oversized documents and type confusion. XML risks include external entities and entity expansion. Safe APIs choose one format, validate it strictly, and configure parsers defensively.

## 1. Fundamentals: what data formats do

An API moves structured data. The sender turns an internal object into text or bytes. This is serialization. The receiver turns the text back into an object. This is deserialization. The format defines the rules for this translation.

JavaScript Object Notation (JSON) is a lightweight text format derived from JavaScript object literals. It was standardised as RFC 8259. JSON represents data as objects, arrays, strings, numbers, booleans, and null. It is the dominant format for web APIs because it is small and easy for browsers to handle.

Extensible Markup Language (XML) is a markup language defined by the World Wide Web Consortium (W3C). It uses tags to mark structure. XML supports attributes, namespaces, comments, and document type definitions. These features make it expressive but also complex to parse safely.

> [!note]+ Terminology
>
> Serialization is the conversion of an object into a format that can be stored or transmitted. Deserialization is the reverse conversion. A schema is a formal description of valid document structure. A parser is software that reads a document and builds an internal representation. A namespace is a named scope that disambiguates XML element names.

### 1.1 A side-by-side example

The same record in both formats:

```json
{
  "user": {
    "id": 42,
    "name": "Alice",
    "active": true,
    "roles": ["reader", "editor"]
  }
}
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<user xmlns="http://example.local/users" id="42">
  <name>Alice</name>
  <active>true</active>
  <roles>
    <role>reader</role>
    <role>editor</role>
  </roles>
</user>
```

The JSON version is shorter. The XML version carries a namespace and attributes. Both represent the same logical data. The JSON number `42` and the XML attribute `id="42"` are both strings on the wire until a parser assigns a type. An application that assumes a type without checking is exposed to type confusion, covered in [[Type-Confusion]].

### 1.2 Why format choice matters for security

Format choice changes the parser. Every parser is a piece of software with its own defaults and bugs. A JSON parser may accept duplicate keys with last-value-wins behaviour. An XML parser may resolve external entities. Both behaviours can be exploited if the application does not validate the result.

The format also changes how attackers hide data. JSON can use Unicode escapes to write the same character in different ways. XML can use character entities and namespaces to create elements that one component reads differently from another. These differences lead to parser differential attacks, covered in [[Parser-Differential-Behavior]].

## 2. Architecture and technical internals

### 2.1 JSON grammar and parsing

JSON is defined by RFC 8259. The grammar is small. An object is a set of name and value pairs. An array is an ordered list of values. Strings use double quotes and backslash escapes. Numbers follow a simple decimal syntax. There are no comments and no trailing commas.

Parsing happens in two stages. A lexical stage breaks text into tokens. A syntax stage builds a tree. Many parsers then map the tree to native objects. Security issues arise at each stage.

- Deeply nested structures can exhaust the call stack during parsing.
- Very large numbers can lose precision or exceed integer ranges.
- Duplicate keys can be resolved differently by different parsers.
- Escaped characters can produce values that bypass simple string filters.

A safe parser limits nesting depth, document size, and number length. Application validation then checks that values match an expected schema. The note [[API-Input-Validation]] explains schema validation.

### 2.2 JSON schemas and validation

A JSON Schema is a document that describes the expected shape of JSON data. It can state required fields, types, ranges, and patterns. FastAPI uses Pydantic models, which serve a similar role in Python.

```python
from pydantic import BaseModel, Field

class UserCreate(BaseModel):
    name: str = Field(min_length=1, max_length=100)
    age: int = Field(ge=0, le=150)
    roles: list[str] = []
```

This model rejects an empty name, a negative age, and an age above 150. It constrains the type of each field. The security value is that invalid data never reaches business logic. A common error is to accept a raw dictionary from `request.json()` and use values without validation. The note [[Request-Validation-and-Response-Serialization]] explains the full pipeline.

### 2.3 XML structure and features

XML documents have a prolog, a root element, and nested elements. Important features include:

- Attributes, which hold data inside a start tag.
- Namespaces, which prefix element names with a uniform resource identifier (URI).
- Document type definitions (DTDs), which declare structure and entities.
- Entities, which expand into other text when the document is parsed.
- CDATA sections, which tell the parser not to interpret markup inside them.

Each feature adds parser work and potential risk. DTDs are the most dangerous for untrusted input because they can declare external entities. An external entity can instruct the parser to read a local file or make a network request. This is XML external entity (XXE) processing. The note [[XML-External-Entity]] explains the attack, and [[XML-Parser-Configuration]] explains the safe configuration.

### 2.4 XML schemas

XML Schema Definition (XSD) is a W3C language for describing XML structure. A service that validates incoming XML against an XSD rejects unexpected elements and attributes. This reduces the chance that a hidden element is processed by one component but ignored by another. Validation must happen after safe parsing and before business logic.

```mermaid
flowchart TD
  A["Incoming document"] --> B{"Format declared?"}
  B -- "JSON" --> C["Parse with size and depth limits"]
  B -- "XML" --> D["Parse with DTD disabled"]
  C --> E["Validate against schema"]
  D --> E
  E --> F{"Valid?"}
  F -- "No" --> G["Return 400 generic error"]
  F -- "Yes" --> H["Pass typed object to logic"]
```

The figure shows a safe pipeline. The format is selected from the `Content-Type` header. Each parser is configured for its own risks. Validation produces a typed object. Only valid objects reach business logic. A common error is to skip the validation step and read fields directly from the parsed tree.

## 3. Security analysis

### 3.1 Attack surface of JSON

JSON risks include:

- Deep nesting that exhausts parser stack or memory.
- Large documents that consume bandwidth and memory.
- Duplicate keys that cause inconsistent interpretation between components.
- Type confusion when a string is used where a number was expected.
- Prototype pollution in JavaScript when a parser merges objects unsafely.
- Injection into downstream systems when JSON values are concatenated into queries or commands.

Prototype pollution is specific to JavaScript. An attacker sends a key such as `__proto__` that modifies the base object prototype. The fix is to use a parser that ignores or rejects such keys and to avoid merging untrusted objects into application configuration.

### 3.2 Attack surface of XML

XML risks include:

- External entities that read local files or reach internal addresses.
- Entity expansion that multiplies a small document into a large one, known as a billion laughs attack.
- Namespace confusion that lets an attacker craft elements accepted by one validator and ignored by another.
- XPath injection when values are concatenated into XPath expressions.
- Large attributes or deep nesting that exhaust memory.

XPath injection is similar to SQL injection but targets XML queries. The note [[XPath-Injection]] explains it. The defence is parameterised XPath expressions or a safer API.

> [!warning]+ Parser differential
>
> When two components parse the same document differently, an attacker can satisfy a validator with one interpretation and drive a downstream system with another. This is a parser differential attack. It often appears when a web application firewall parses JSON or XML differently from the application server. The application must always perform its own validation.

### 3.3 Root causes

Format-related failures trace to three causes.

1. The parser uses permissive defaults. DTDs are enabled, or depth is unlimited.
2. The application reads raw fields instead of validated typed values.
3. The application accepts multiple formats and chooses the parser based on an untrusted header without a clear policy.

Each cause has a fix. Configure the parser securely. Validate against a schema. Support one format per endpoint where possible.

### 3.4 Detection and prevention

Detection includes logging parser errors, alerting on large or deeply nested documents, and monitoring for external entity resolution attempts. Prevention follows these steps.

1. Fix one format per endpoint and document it in the OpenAPI Specification, covered in [[OpenAPI-Specifications]].
2. Cap request body size and nesting depth.
3. Disable DTDs and external entity resolution in XML parsers.
4. Validate every document against a strict schema.
5. Use typed values from the validated result, not raw strings.
6. Reject duplicate keys where the parser allows detection.
7. Patch parser libraries and track them in the inventory.

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Insecure and secure JSON parsing in Express.js

The insecure example trusts raw JSON.

```javascript
// INSECURE: raw body used without validation
const express = require('express');
const app = express();
app.use(express.json({ limit: '10mb' }));

app.post('/login', (req, res) => {
  const { username, password, role } = req.body;
  // role comes from the client and may grant admin access
  res.json({ welcome: username, role });
});
```

This code accepts a 10 megabyte body and trusts a `role` field from the client. An attacker can send `role: "admin"` and receive administrative status. The limit is also high enough to waste memory. The secure version uses a schema and drops unknown fields.

```javascript
// SECURE: strict schema, small limit, unknown fields stripped
const { z } = require('zod');

const LoginSchema = z.object({
  username: z.string().min(1).max(100),
  password: z.string().min(1).max(200)
}).strict();

app.use(express.json({ limit: '16kb' }));

app.post('/login', (req, res) => {
  const parsed = LoginSchema.safeParse(req.body);
  if (!parsed.success) return res.status(400).json({ error: 'invalid input' });
  const role = lookupRole(parsed.data.username);
  res.json({ welcome: parsed.data.username, role });
});

app.listen(3000, '127.0.0.1');
```

The schema has `.strict()`, which rejects unexpected fields. The role is looked up from a trusted source instead of the request. The body limit is reduced to 16 kilobytes. Install dependencies with `npm install express zod`. Illustrative response to a valid request is `{"welcome":"alice","role":"reader"}`. This output is not captured evidence.

### 4.2 Secure XML parsing in Python

```python
# SECURE: defusedxml and schema validation
from defusedxml.ElementTree import fromstring

ALLOWED = {'name', 'active'}

def parse_user(xml_bytes):
    root = fromstring(xml_bytes)  # DTD and entities blocked
    if root.tag != 'user':
        raise ValueError('unexpected root')
    result = {}
    for child in root:
        local = child.tag.split('}')[-1]
        if local not in ALLOWED:
            raise ValueError('unexpected field')
        result[local] = child.text
    return result
```

This code uses `defusedxml` to block dangerous constructs. It checks the root element name and rejects fields that are not in an allowlist. It strips the namespace prefix by taking the part after `}` so that a namespaced look-alike is treated consistently. Install with `pip install defusedxml`. The vulnerable alternative is `xml.etree.ElementTree.fromstring` on untrusted input without hardening. Avoid it.

### 4.3 Content negotiation with a clear policy in FastAPI

```python
from fastapi import FastAPI, HTTPException, Request

app = FastAPI()

@app.post('/ingest')
async def ingest(request: Request):
    content_type = request.headers.get('content-type', '')
    if content_type.startswith('application/json'):
        body = await request.json()
        return {'format': 'json', 'keys': sorted(body.keys())}
    raise HTTPException(status_code=415, detail='unsupported media type')
```

This endpoint accepts only JSON and returns 415 Unsupported Media Type for anything else. An insecure alternative would try several parsers based on the body content. That allows an attacker to choose the weakest parser. Install FastAPI and Uvicorn locally and bind to `127.0.0.1`. The illustrative response for a JSON body with keys `a` and `b` is `{"format":"json","keys":["a","b"]}`. This output is not captured evidence.

## 5. Advanced topics

### 5.1 Canonicalization

Canonicalization is the process of converting a document into a single standard form before validation or signing. Two documents that look different can have the same canonical form. For example, a JSON key may be written with an escape or directly. Canonicalization matters for signatures and for comparisons. A system that signs a raw document but validates a canonical version can be attacked if the two differ. XML canonicalization is a W3C standard used by XML signatures.

### 5.2 Format confusion in gateways

A gateway may parse JSON for rate limiting while the backend parses XML. An attacker can craft a payload that the gateway sees as small and the backend sees as large. Consistent parsing across layers reduces this risk. The note [[API-Gateways]] explains gateway responsibilities.

### 5.3 Binary alternatives

Protocol Buffers and MessagePack are binary formats that reduce size and remove some text-escaping risks. They are used by gRPC, covered in [[gRPC-Fundamentals]]. Binary formats are harder to inspect, so logging and testing tools must decode them. Security improves only if parsing is bounded and schemas are enforced.

### 5.4 Research and current practice

Research on JSON security highlights duplicate keys, Unicode edge cases, and parser differences between languages. The RFC 8259 text notes that names within an object should be unique but does not require parsers to reject duplicates. Applications that need strict behaviour must add their own check. XML security research centres on XXE and signature wrapping. The OWASP XML External Entity Prevention Cheat Sheet is a primary reference for safe configuration.

> [!important]+ Key takeaway
>
> JSON and XML are data formats, not security controls. Each parser has defaults that can be dangerous. Cap size and depth, disable DTDs and external entities, validate against a strict schema, and use typed values. Support one format per endpoint where possible. Never let an untrusted header choose a permissive parser.

## 6. Summary

JSON and XML serialise structured data for APIs. JSON is compact and type-light. XML is verbose and feature-rich. JSON risks include deep nesting, large bodies, duplicate keys, and type confusion. XML risks include external entities, entity expansion, and namespace confusion. Safe handling requires parser hardening, size and depth limits, strict schema validation, and a clear content-type policy. Examples in Express.js, Python, and FastAPI show secure alternatives to permissive parsing.

## 7. Extended analysis: parser configuration in practice

Parser configuration is where format security is won or lost. A parser is a library with defaults chosen for general use, not for hostile input. A developer who accepts the defaults inherits behaviour that may be dangerous. The secure approach is to select a parser designed for untrusted data, configure it explicitly, and wrap it in validation. This section makes those steps concrete for the two common formats.

JSON parsers differ in three important behaviours. The first is depth. A document with thousands of nested arrays can exhaust the stack during parsing. Many parsers allow the application to set a maximum depth. The second is duplicate keys. RFC 8259 says that names within an object should be unique but does not require a parser to reject duplicates. One parser may keep the first value and another the last. A gateway and an application that disagree can be exploited. The third is number handling. A very large integer may be converted to a floating point value and lose precision, which can change an identifier used for authorization.

A secure JSON pipeline chooses one parser, configures limits, and rejects duplicate keys where the library supports it. The following Python example uses a strict configuration and a schema check.

```python
import json
from jsonschema import validate, ValidationError

SCHEMA = {
    'type': 'object',
    'additionalProperties': False,
    'required': ['name', 'age'],
    'properties': {
        'name': {'type': 'string', 'maxLength': 100},
        'age': {'type': 'integer', 'minimum': 0, 'maximum': 150}
    }
}

def parse_user(body: bytes):
    if len(body) > 16384:
        raise ValueError('too large')
    data = json.loads(body)
    validate(data, SCHEMA)
    return data
```

This code caps the body at 16 kilobytes, parses with the standard library, and validates against a schema that rejects unknown properties. Install with `pip install jsonschema`. A common error is to call `json.loads` on input that has not been size-limited. A common error in JavaScript is merging parsed objects into configuration, which can trigger prototype pollution, covered in CWE-1321.

XML parsers have a longer list of dangerous features. Document type definitions allow entity declarations. External entities can read local files or make network requests. Entity expansion can turn a small document into a large one. A hardened parser disables DTDs entirely. If a service must accept a DTD for business reasons, it must at minimum disable external general entities and external parameter entities, and cap expansion. The note [[XML-Parser-Configuration]] explains the settings for common languages.

The following table summarises the differences that matter to an application developer.

| Behaviour | JSON | XML |
|---|---|---|
| External resource loading | Not applicable | Possible through entities, must be disabled |
| Duplicate or repeated names | Duplicate keys, parser dependent | Repeated elements, schema dependent |
| Namespace handling | Not applicable | Required to disambiguate names |
| Comments in document | Not allowed | Allowed and must be handled |
| Schema language | JSON Schema | XML Schema Definition |
| Canonicalisation | Limited standardisation | W3C canonicalisation standard |

A useful lab exercise sends a small set of hostile documents to a local service and records the response. A JSON document with 500 levels of nesting should be rejected. A JSON object with the same key twice should be rejected or handled consistently. An XML document with an external entity pointing to a local file should be rejected without reading the file. An XML document with a deeply nested element chain should be rejected. A document with a hostile content type should not reach a parser at all. The note [[API-Fuzzing]] explains how to automate such tests.

> [!note]+ Consistent parser policy
>
> Choose one parser per format and use it everywhere. A gateway that uses a different parser from the application creates a parser differential. If the two disagree about a value, an attacker can satisfy the gateway and exploit the application. Consistency is a security control.

The final layer is output. A parsed value may be valid but unsafe in a particular context. A string that is safe in a JSON response may be dangerous when inserted into HTML. A value that is safe in HTML may be dangerous in a shell command. The note [[Context-Sensitive-Output-Encoding]] explains context. Format security ends only when data reaches its final destination through a safe API such as a parameterised query.

## References

- [RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259) - Internet Engineering Task Force. 2017. Accessed 2026-11-26.
- [Extensible Markup Language 1.0 - W3C](https://www.w3.org/TR/xml/) - World Wide Web Consortium. Accessed 2026-11-26.
- [XML Schema 1.1 - W3C](https://www.w3.org/TR/xmlschema11-1/) - World Wide Web Consortium. Accessed 2026-11-26.
- [OWASP XML External Entity Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [defusedxml documentation](https://github.com/tiran/defusedxml) - defusedxml project. Accessed 2026-11-26.
- [Zod documentation](https://zod.dev/) - Zod project. Accessed 2026-11-26.
- [Pydantic documentation](https://docs.pydantic.dev/) - Pydantic project. Accessed 2026-11-26.
- [CWE-1321: Prototype Pollution](https://cwe.mitre.org/data/definitions/1321.html) - MITRE. Accessed 2026-11-26.
