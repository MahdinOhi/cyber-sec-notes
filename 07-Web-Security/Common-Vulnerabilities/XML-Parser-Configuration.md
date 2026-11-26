---
title: XML Parser Configuration
aliases:
  - Secure XML Parser Configuration
  - XML Parser Hardening
tags:
  - web-security
  - xml
  - parser
  - defense
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# XML Parser Configuration

> [!info]+ Key idea
>
> XML parser configuration decides whether a parser resolves external entities, loads DTDs, allows network access, and enforces size limits. Secure configuration turns a dangerous parser into a safe data reader. Centralize the configuration in one helper so applications cannot accidentally use permissive defaults.

## 1. Fundamentals

### Definition

Parser configuration is the set of options passed to an XML parser before it reads a document. Options control features such as entity resolution, DTD loading, network access, document size, entity expansion limits, and namespace handling.

A secure baseline disables anything that turns document content into an action. It keeps limits active so that a small input cannot consume large resources.

### Why configuration matters

Different libraries have different defaults. A library may be safe in one version and permissive in another. An application may create parsers in many places with inconsistent options. Centralizing parser creation removes this inconsistency.

### Core settings

| Setting | Secure value | Reason |
|---|---|---|
| External entity resolution | Disabled | Prevents file and network reads |
| DTD loading | Disabled or restricted | Removes entity declarations |
| Network access | Disabled | Prevents blind external requests |
| Entity expansion limit | Low or zero | Prevents expansion attacks |
| Document size limit | Small, explicit | Prevents resource exhaustion |
| Tree depth | Limited | Prevents deep nesting attacks |
| Namespace processing | Enabled if needed | Avoids interpretation differences |

### Simple illustrative example

A lab has two parsers. One uses default options and accepts a document with a DTD. The other uses a hardened configuration and rejects the same document. The difference is configuration, not application logic. This is illustrative and local.

### Importance

Parser configuration is the direct control for XXE described in [[XML-External-Entity]]. It also reduces parser differential risks in [[Parser-Differential-Behavior]] and is part of [[Secure-Parsing]].

## 2. Technical internals

### Parser pipeline

```mermaid
flowchart TD
  A["XML bytes received"] --> B["Security limits on size and depth"]
  B --> C["Tokenizer reads markup"]
  C --> D{"DTD allowed?"}
  D -->|No| E["Reject declaration"]
  D -->|Yes| F["Entity table built"]
  F --> G{"External resolution allowed?"}
  G -->|No| H["Ignore or reject external reference"]
  G -->|Yes| I["Resource read"]
  C --> J["Document tree produced"]
```

The diagram places limits before tokenization and rejects DTD declarations early. The safest configuration avoids building an entity table at all for untrusted input.

### Feature flags

Common libraries expose flags with names such as:

- `resolve_entities` or `processEntities`
- `load_dtd` or `allowDTD`
- `no_network` or `allowExternalEntities`
- `huge_tree` or depth limits

Names vary by library and version. Always verify against official documentation. Do not copy configuration from an unrelated library.

### Size and depth limits

A parser may accept a document with millions of nested elements. Even without entities, building the tree can exhaust memory. Set a maximum body size at the web server and a maximum depth in the parser. Reject documents that exceed either limit.

### Secure defaults through wrappers

Create a single function that returns a configured parser. All application code calls that function. Add a test that asserts the function's options. This prevents a new developer from constructing a permissive parser directly.

### Detection

Search for parser construction calls and check that each uses the shared wrapper. Review dependency updates for changes in default options. Add a configuration test that attempts a harmless DTD declaration and asserts rejection.

## 3. Security analysis

### Threat model

The attacker controls XML bytes. The parser may resolve external references or build a huge tree. The defender controls parser options and limits.

### Attack surface

- Every XML parsing entry point.
- Libraries with permissive defaults.
- Configuration copied between services.
- Parsers in third-party dependencies.

### Root cause

The root cause is inconsistent or permissive parser configuration applied across a trust boundary.

### Affected components

- XML libraries.
- Application parser wrappers.
- Web server body limits.
- Logging and error handling.

### Prerequisites

1. Untrusted XML reaches a parser.
2. The parser configuration permits dangerous features.
3. The server can access local files or network destinations.

### Mechanism

The attacker includes declarations or deeply nested structures. The parser acts on them because the configuration allows it. The result is disclosure, request activity, or resource exhaustion.

### Impact

- Local file disclosure.
- Outbound requests from the server.
- Denial of service.
- Inconsistent interpretation that defeats validation.

### Detection

Automated tests should submit a harmless DTD document, an oversized document, and a deeply nested document. All should be rejected. Runtime monitoring should alert on outbound requests initiated during parsing.

### Limitations

- A hardened parser does not validate business meaning. Schema validation is a separate step.
- Configuration that disables DTD processing may break legitimate XML that uses entities.
- Third-party libraries may create their own parsers. Review their settings.

## 4. Practical implementation

### Hardened Python parser wrapper

```python
# Lab-safe shared parser factory.
from lxml import etree

MAX_DOCUMENT_BYTES = 64 * 1024

def make_xml_parser():
    return etree.XMLParser(
        resolve_entities=False,
        no_network=True,
        load_dtd=False,
        huge_tree=False,
        remove_comments=True,
        recover=False,
    )

def parse_xml(data: bytes):
    if len(data) > MAX_DOCUMENT_BYTES:
        raise ValueError("Document too large")
    if b"<!DOCTYPE" in data.upper():
        raise ValueError("DTD not allowed")
    parser = make_xml_parser()
    return etree.fromstring(data, parser=parser)
```

The wrapper sets secure options, limits size, and rejects DTD declarations explicitly before parsing. `recover=False` prevents the parser from silently accepting malformed input. Dependencies are Python 3.11 and `lxml`.

### Vulnerable Python pattern

```python
# Lab only. Do not deploy.
from lxml import etree

def parse_any(data):
    parser = etree.XMLParser(resolve_entities=True, no_network=False, load_dtd=True)
    return etree.fromstring(data, parser=parser)
```

This parser is explicitly permissive. It is shown only to make the contrast clear.

### Corrected Django view using the wrapper

```python
# Lab-safe: one hardened path for untrusted XML.
from django.http import HttpResponse, HttpResponseBadRequest

def import_xml(request):
    body = request.body
    try:
        root = parse_xml(body)
    except (ValueError, etree.XMLSyntaxError):
        return HttpResponseBadRequest("Invalid XML")
    return HttpResponse("accepted")
```

Import `etree` in the module. Dependencies are Python 3.11, Django, and `lxml`.

### Corrected Express.js parser wrapper

```javascript
// Lab-safe shared XML parser configuration.
const { XMLParser } = require("fast-xml-parser");

function makeParser() {
  return new XMLParser({
    processEntities: false,
    ignoreAttributes: false,
    allowBooleanAttributes: false,
    parseTagValue: false,
    trimValues: true,
  });
}

function parseXml(text) {
  if (typeof text !== "string" || text.length > 65536) {
    throw new Error("Invalid document");
  }
  if (/<!DOCTYPE/i.test(text)) {
    throw new Error("DTD not allowed");
  }
  return makeParser().parse(text);
}
```

The wrapper rejects DTD declarations, limits size, and disables entity processing. Dependencies are Node.js 20 or later and `fast-xml-parser`. Verify option names against the installed version.

### Testing method

1. Create a harmless XML document with a DTD declaration in the lab.
2. Submit it to the permissive parser and observe acceptance.
3. Submit it to the hardened wrappers and confirm rejection.
4. Submit a deeply nested document and confirm rejection by size or depth limits.
5. Label outputs as illustrative.

## 5. Advanced topics

### Schema validation

After secure parsing, validate the document against an XML Schema Definition (XSD). Schema validation restricts structure and types. It does not replace parser hardening because it usually runs after parsing.

### Library governance

Track XML libraries in a software inventory. When a library is updated, re-run the security configuration test. A changed default can silently reintroduce XXE.

### Central platform services

In large systems, provide a document parsing service with hardened configuration. Applications send documents to the service and receive plain data. This reduces the number of parser configurations to audit.

### Trade-offs

Strict configuration may reject real documents that use DTDs. For web APIs, reject them at the boundary and provide a separate trusted pipeline for legacy documents that require entities.

> [!note]+ Related notes
>
> XXE mechanism in [[XML-External-Entity]], differentials in [[Parser-Differential-Behavior]], type issues in [[Type-Confusion]], and general rules in [[Secure-Parsing]].

### Worked configuration comparison (illustrative)

The following two lab configurations show the difference in one view. No real document is parsed here.

```text
permissive: resolve_entities true, load_dtd true, no_network false, huge_tree true
hardened:   resolve_entities false, load_dtd false, no_network true, huge_tree false
```

The permissive configuration allows a document to build an entity table, fetch resources, and create very large trees. The hardened configuration removes each of those capabilities. The application code that consumes the resulting tree is identical.

```text
same document + permissive parser = external content substituted
same document + hardened parser = declaration rejected
```

This is why configuration belongs in a shared helper. A developer who writes a one-off parser call can silently undo the protection.

### Detailed option meanings

- Entity resolution controls whether entity references are replaced with their declared values. Disable it.
- DTD loading controls whether the parser reads a declaration block. Disable it for untrusted input.
- Network access controls whether the parser may fetch a referenced resource. Disable it even when DTD loading is off.
- Tree limits control depth and node count. Keep them active.
- Recovery mode controls whether malformed documents are accepted with best effort. Disable it so that malformed input fails clearly.
- Comment and processing-instruction handling can be disabled when the application does not need them, reducing the surface.

Option names differ between libraries. Verify them against the exact version in use. A rename in a new version can leave a setting inactive.

### Schema validation after parsing

A hardened parser produces plain data. Schema validation then restricts structure and types. Use an XML Schema Definition where XML is required. Validate after parsing because schema validation cannot prevent parsing-time behavior. Keep the schema deny-by-default so that unknown elements are rejected.

### Configuration testing in continuous integration

Write a test that constructs the parser from the shared helper and inspects its options where the library exposes them. Add a functional test with a harmless DTD document and assert rejection. Run both tests on every dependency update. A changed default is a common way for a previously safe application to become vulnerable without a code change.

### Common mistakes

- Copying configuration from a different library with different option names.
- Assuming a deny list of entity names is enough.
- Allowing recovery mode so that malformed documents still parse.
- Forgetting an XML parser inside a third-party component.
- Leaving network access enabled because the application might need it elsewhere.

### Defense summary

Centralize parser creation, disable dangerous features, keep limits active, reject DTD declarations for untrusted input, and test the configuration after every dependency change. See [[Secure-Parsing]] for the wider pattern.

> [!note]+ Related notes
>
> XXE mechanism in [[XML-External-Entity]], differentials in [[Parser-Differential-Behavior]], type issues in [[Type-Confusion]], and general rules in [[Secure-Parsing]].

### Detailed option map for common libraries

The following table maps the ideas to common option names. It is a learning aid, not a copyable configuration for every version.

| Goal | Python lxml | Python defusedxml | JavaScript fast-xml-parser |
|---|---|---|---|
| Stop entity substitution | resolve_entities false | handled by library | processEntities false |
| Stop DTD loading | load_dtd false | handled by library | reject DOCTYPE in code |
| Stop network fetches | no_network true | handled by library | reject DOCTYPE in code |
| Keep tree limits | huge_tree false | handled by library | size check in code |
| Reject malformed input | recover false | library rejects | parser rejects |

The table shows why a shared helper matters. The same policy is expressed with different names in each library. A developer copying a setting from one library into another may set an option that does nothing. Read the documentation for the exact installed version and verify with a functional test rather than trusting the name.

### Handling documents that legitimately need DTDs

Some industries exchange XML documents with DTDs. A public endpoint that accepts such documents should not use a general-purpose parser. Provide a separate ingestion path for trusted partners. Authenticate the sender, validate the document against a known schema, and run parsing in an isolated worker with no network access. Keep the general public path strict.

An alternative is to convert the document at the boundary. A trusted upstream service can strip the DTD and produce a simplified document. The application then parses only plain data. This moves the risk to one auditable component.

### Error handling and information leakage

Parser exceptions often contain fragments of the input. Returning that text to the client can disclose file paths or substituted values. Catch parser exceptions and return a generic message. Keep the detailed exception in an internal log with a correlation identifier. This applies to size-limit errors and depth errors as well as syntax errors.

### Resource accounting

Track parsing cost per request. Count bytes read, nodes created, and elapsed time. A request that approaches a limit should be rejected early. In a multitenant system, account for cost by tenant so that one user cannot repeatedly consume parsing capacity. A simple token bucket at the edge reduces the load before the parser is invoked.

### Verification evidence to keep

Record the exact option set used by the shared parser, the library name and version, and the results of the hostile input tests. Keep these records with the release notes. When an incident occurs, this evidence shows whether the parser was configured correctly at the time. Without it, a review cannot distinguish a configuration flaw from a library flaw.

### Common mistakes revisited

- Enabling an option because a sample configuration used it without understanding the effect.
- Testing only well-formed documents and never malformed ones.
- Forgetting that a dependency may create its own parser with defaults.
- Leaving the shared helper unused in a new endpoint.
- Assuming that a schema validator runs before parsing.

### Historical background and evolution of XML parsing

XML was standardised in the late 1990s as a portable document format. Early parsers were designed for documents produced by trusted partners. Features such as external entities and DTDs were useful because organisations exchanged reusable definitions. Security was not a primary design goal. When XML became a transport for web services, those features remained enabled in many libraries by default.

The first widely reported class of parser-driven disclosure attacks showed that a document could ask a parser to read a local file. Library maintainers responded with hardened defaults and dedicated safe parsing packages. Application developers also learned to configure parsers explicitly. The current guidance is to disable DTD processing for untrusted input and to use a maintained wrapper that encodes the policy once.

The evolution continues. Library defaults change between major versions, and a configuration that was safe in one release may not be safe in the next. This is why functional tests matter more than copied configuration snippets. A test that submits a harmless DTD document and asserts rejection gives evidence that the deployed parser behaves as intended, regardless of version.

### Worked lab exercise for configuration verification

A learner sets up a local Django endpoint that accepts XML and an Express.js endpoint with the same behaviour. Both use the shared parser helpers from this note. The learner then prepares three harmless documents. The first is plain structured data. The second contains a DTD declaration with an internal entity. The third nests elements deeply without a DTD.

For each document, the learner records the HTTP status, the response body, and whether the parser logged an error. The expected results are acceptance for the first document and rejection for the other two. The learner also inspects the application's outbound network log to confirm that no request was generated during parsing. All values are dummy values and the service runs only on localhost.

After recording the results, the learner changes one parser option to a permissive value and repeats the test. The DTD document should now be accepted, which demonstrates that the option matters. The learner restores the secure option and confirms that the original behaviour returns. This exercise turns an abstract configuration into observed behaviour and provides evidence that the helper is effective.

### Operational considerations in production

Production systems usually parse XML in several places: request handlers, message consumers, scheduled imports, and identity document validation. Each place must use the same helper. A useful audit step is to search the code base for parser constructor calls and count how many bypass the helper. The target is zero. Where a third-party library constructs its own parser, configure it or wrap it.

Resource limits should be applied at the edge as well as in the parser. A reverse proxy that caps request bodies stops oversized documents before they reach application code. The parser then applies its own limits as a second layer. This is defence in depth: if one layer is misconfigured, the other still holds.

### Research and trade-offs

Research on XML security has focused on parser defaults and on the interaction between DTD processing and schema validation. The general finding is that disabling DTD processing is the simplest reliable control for untrusted input. Allowing DTDs with external resolution disabled is a compromise for environments that need declarations, but it leaves a larger surface to audit.

The trade-off is compatibility. Some industry documents require DTDs. A practical approach is to keep the public endpoint strict and provide a separate authenticated ingestion path for those documents. The cost is an extra component, but the risk is concentrated in one place that can be monitored closely.

### Threat model summary

The asset is parser behaviour. The attacker controls document structure. The entry points are every XML parsing call. The assumption that fails is that library defaults are safe and stable across versions.

The threat actor may be any client or partner. The attacker's capability is including declarations, entities, or deep structures. The impact is disclosure, outbound requests, or denial of service.

The defender's controls are a shared parser helper, explicit option settings, edge size limits, DTD rejection, and functional tests after dependency upgrades. Documents that require DTDs use a separate authenticated path.

Verification evidence includes the exact option set, library name and version, hostile input test results, and a record of the startup check for runtime settings. Keep this with the release notes.

### Residual risk and review cadence

Configuration drift is the main residual risk. A deployment manifest may change an option or a dependency may rename one. Keep the functional DTD test in the release suite so that drift is detected by behaviour rather than by inspection.

Review the list of XML consumers quarterly. Add any new consumer to the shared helper. Where a dependency constructs its own parser, configure it or replace it. Document the exception if neither is possible.

## References

- [OWASP XML External Entity Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [lxml XMLParser documentation](https://lxml.de/api/lxml.etree.XMLParser-class.html) — lxml contributors. Accessed 2026-11-26.
- [fast-xml-parser documentation](https://github.com/NaturalIntelligence/fast-xml-parser) — fast-xml-parser contributors. Accessed 2026-11-26.
- [W3C XML 1.0 specification](https://www.w3.org/TR/xml/) — W3C. Accessed 2026-11-26.
- [CWE-611: Improper Restriction of XML External Entity Reference](https://cwe.mitre.org/data/definitions/611.html) — MITRE. Accessed 2026-11-26.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — OWASP. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: XXE](https://portswigger.net/web-security/xxe) — PortSwigger. Accessed 2026-11-26.
- [Django request body documentation](https://docs.djangoproject.com/en/stable/ref/request-response/) — Django Software Foundation. Accessed 2026-11-26.
