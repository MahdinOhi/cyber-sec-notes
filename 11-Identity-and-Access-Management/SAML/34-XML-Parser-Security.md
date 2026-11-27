---
title: SAML XML Parser Security
module: Identity and Access Management
category: SAML
difficulty: Advanced
tags:
  - saml
  - xml
  - parser
  - dos
  - defusedxml
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SAML XML Parser Security

> [!info]+ Key idea
>
> A SAML message is untrusted XML that arrives through the browser. The parser is the first component to touch it, so parser settings are a security boundary. Disable DTDs and external entities, prevent entity expansion and network access, limit document size, and avoid changing the document before signature verification.

## 1. Introduction: the parser is part of the trust boundary

Before a service provider can verify a signature or read an attribute, it must parse the XML. Parsing sounds like a neutral operation, but XML is a rich format with features that can read files, make network requests, and consume large amounts of memory. An attacker who can post XML to the assertion consumer service can exercise those features directly.

SAML deployments inherit all the classic XML parser risks and add a few of their own. The same document must be parsed once for signature verification and then used for the application's decisions. If the parser changes the document between those steps, the signature may verify over different bytes than the application reads. That connection between parser behaviour and signature correctness is what makes parser security a SAML topic rather than only a general secure-coding topic.

> [!warning]+ Parse safely before any cryptography
>
> External entity resolution and entity expansion happen during parsing, before signature verification can protect anything. A hardened parser stops these attacks at the earliest point. See [[35-XXE]] for the external entity mechanism in detail.

The examples use a local IdP and synthetic identities as in [[38-Local-IdP-SP-Setup]].

## 2. XML features that create risk

### 2.1 Document type definitions and external entities

A document type definition (DTD) can declare entities, including entities whose content comes from a URI. If the parser resolves them, an attacker can read local files, make outbound requests, or create server-side request forgery. This is XML External Entity (XXE) processing, catalogued as CWE-611. The OWASP XML External Entity Prevention Cheat Sheet and the MITRE entry describe the same mechanism and its consequences.

### 2.2 Entity expansion denial of service

Nested entities can expand a small input into a very large output. The classic "billion laughs" pattern declares entities that reference other entities repeatedly. A parser that expands them can exhaust memory. A related attack, the quadratic blowup, uses a large entity referenced many times. Both are prevented by disabling entity expansion and DTD loading.

### 2.3 XPath and XSLT injection

XML Signature supports transforms, including XPath and XSLT. If a verifier accepts arbitrary transforms, an attacker can select unexpected nodes or trigger expensive computation. The W3C XML Signature Best Practices document gives examples of XPath expressions that select nothing because of a misspelled function name and raise no error, and XSLT that runs nested loops over the whole document. Whitelist transforms and reject XSLT and XPath in SAML signatures. See [[27-XML-Signature-Wrapping]].

### 2.4 External URI references in signatures

A `<ds:Reference>` can contain a URI that points outside the document. A verifier that dereferences it can be tricked into reading local files or making outbound requests with side effects. W3C Best Practice 8 recommends controlling external references, and many SAML deployments disallow them entirely.

### 2.5 Duplicate IDs and namespace confusion

XML does not enforce unique ID values unless a schema declares an attribute as type `ID`. Duplicate IDs allow reference resolution to select a different node than the application expects. Namespace prefixes can be rebound in different parts of a document, so code that matches on a prefix rather than a namespace URI can be fooled. A parser that has no schema information may accept structures that a schema-validating parser rejects.

### 2.6 Decompression and size attacks

The HTTP Redirect binding uses DEFLATE compression. A small compressed payload can expand to a large document. Without a limit on the decompressed size, an attacker can exhaust memory. Apply a maximum decompressed length before parsing. The same principle applies to base64 decoding in POST binding: check the encoded field length before decoding.

### 2.7 Canonicalization differences

Signatures are computed over canonical bytes. If the application pretty-prints the XML, removes whitespace, reorders attributes, or re-encodes text before verification, the digest changes. A parser setting such as `remove_blank_text` must not be used on a signed document. Verify first, then use the parsed tree for application logic without reserialising it.

```mermaid
flowchart TD
  A["Receive encoded SAML message"] --> B["Enforce size limits"]
  B --> C["Decode with safe parser settings"]
  C --> D["Reject DTD and external entities"]
  D --> E["Verify signature on original bytes"]
  E --> F["Validate conditions on parsed tree"]
  F --> G["Create session"]
  B --> X["Reject oversized input"]
  D --> Y["Reject XXE payload"]
  E --> Z["Reject signature failure"]
```

The diagram places parser hardening before verification and keeps the original bytes intact for the signature step.

## 3. Safe parser configuration

### 3.1 Python with lxml

The `lxml` library exposes parser flags that control dangerous features. A safe configuration for SAML is explicit and short.

```python
from lxml import etree

SAFE_PARSER = etree.XMLParser(
    resolve_entities=False,
    no_network=True,
    load_dtd=False,
    dtd_validation=False,
    huge_tree=False,
    remove_blank_text=False,
)

MAX_SAML_BYTES = 1_000_000


def parse_saml(response_bytes: bytes):
    """Parse a SAML response with hostile XML features disabled."""
    if len(response_bytes) > MAX_SAML_BYTES:
        raise ValueError("SAML response too large")
    return etree.fromstring(response_bytes, parser=SAFE_PARSER)
```

Purpose: parse an untrusted SAML document without enabling entity resolution or network access. Prerequisites: Python 3 and `lxml`. Explanation: `resolve_entities=False` stops entity expansion. `no_network=True` blocks outbound fetches. `load_dtd=False` and `dtd_validation=False` prevent DTD processing. `huge_tree=False` keeps libxml2's safety limits on tree depth and text size. `remove_blank_text=False` preserves bytes that the signature may cover. The size check limits memory use before parsing. Expected output: an element tree for a valid document. Error handling: any parse exception must reject the response. Security considerations: do not reuse a permissive parser for SAML elsewhere in the application. Limitations: this is a lab pattern, `NOT_TESTED` here. Testing: feed a document with an external entity and confirm the parser refuses to resolve it.

### 3.2 Python with defusedxml

The `defusedxml` package provides drop-in replacements for the standard library XML modules that disable dangerous constructs. The python3-saml toolkit added `defusedxml` in version 1.2.6 specifically to prevent XML entity expansion and related attacks. When using a maintained SAML library in strict mode, this hardening is already present. Do not bypass it by parsing the raw message yourself with a permissive parser.

```python
from defusedxml.ElementTree import fromstring

root = fromstring(saml_bytes)
```

Purpose: show the minimal safe standard-library parser. Prerequisites: `pip install defusedxml`. Explanation: `defusedxml.ElementTree.fromstring` rejects DTDs and entity declarations that would cause expansion or external access. Expected output: an element root for a safe document, an exception for a hostile one. Error handling: catch the exception and reject. Security considerations: a maintained SAML toolkit is preferable because it also validates the SAML semantics. Limitations: illustrative, `NOT_TESTED` in this environment. Testing: parse a crafted XXE sample in the lab and confirm rejection.

### 3.3 Schema validation

Schema validation against the official SAML schemas rejects many malformed structures, including elements in unexpected places. It can also declare `ID` as type `xsd:ID`, which enforces uniqueness. Use local copies of the schemas from the OASIS specification. Never load a schema or DTD from a URL supplied in the message, and never allow the message to choose which schema file to use.

Be aware that schema validation is not a substitute for SAML semantic checks. A document can be schema-valid and still carry the wrong audience or an expired time window. Use it as an additional structural filter.

## 4. Parser safety and signature correctness together

A subtle risk appears when teams debug signature failures by "cleaning up" the XML. Reformatting, adding an XML declaration, converting line endings, or stripping whitespace changes the bytes that the signature covers. Even a transformation that seems harmless can break verification or, worse, create a situation where verification and application logic see different documents.

Rules for safe handling:

1. Keep the original encoded message and the decoded bytes available for verification.
2. Parse once with safe settings and pass the resulting tree to the verifier and the application.
3. Do not reserialise the document between verification and use.
4. Do not use `remove_blank_text`, pretty printing, or namespace prefix rewriting on signed content.
5. When using a toolkit, read attributes through its accessors rather than by a fresh XPath search of the tree.

Rule 5 is the same principle behind wrapping defence. The verifier must tell the application which node was validated; the application must not go hunting for its own copy. See [[27-XML-Signature-Wrapping]].

## 5. Security analysis

### 5.1 Assets and trust boundaries

The assets are the SP's availability, the confidentiality of files on the SP host, and the integrity of the validation decision. The trust boundary is the ACS endpoint, which accepts raw XML from anyone. Parser settings are part of that boundary just as much as the signature check.

### 5.2 Threats and mitigations

| Threat | Mechanism | Mitigation |
|---|---|---|
| XXE file disclosure | External entity with `file://` URI | Disable DTD and entity resolution |
| XXE server-side request forgery | External entity with `http://` URI | `no_network=True`, allowlist destinations |
| Entity expansion denial of service | Nested or repeated entities | Disable expansion, limit tree size |
| Decompression bomb | Highly compressed Redirect binding payload | Limit decompressed size |
| Transform abuse | XSLT or XPath in signature | Whitelist transforms, reject XSLT |
| Duplicate ID confusion | Two elements with same ID | Schema validation, reject duplicates |
| Canonicalization mismatch | Reformatting before verification | Preserve original bytes |

### 5.3 Residual risk

A hardened parser still processes attacker-controlled input. Memory and CPU limits at the process and container level remain necessary. Network egress restrictions stop any missed external reference from reaching internal services. Treat parser hardening as one layer, not the whole defence.

## 6. Common mistakes and misconceptions

- Assuming a signature check makes parsing safe. Parsing happens first.
- Using the standard library parser with default settings for SAML.
- Reformatting XML to make logs readable before verification.
- Allowing DTDs because an IdP once sent one. Reconfigure the IdP instead.
- Loading schema or DTD files from a URI inside the message.
- Matching elements by namespace prefix instead of namespace URI.
- Forgetting to limit decompressed size in the Redirect binding.
- Using `huge_tree=True` to accept a document that a partner sent, instead of fixing the partner's output.

## 7. Relation to other SAML security topics

- [[35-XXE]] explains external entity attacks in depth.
- [[27-XML-Signature-Wrapping]] explains how structure attacks exploit the verifier/application gap.
- [[28-Signature-Validation-Errors]] covers errors that may originate in parsing or transforms.
- [[36-Weak-Algorithms]] covers transform and algorithm strength.
- [[21-HTTP-Redirect-Binding]] covers the compressed binding.
- [[42-Assertion-Inspection]] shows how to inspect a captured response safely.

## 8. Summary

The XML parser is the first security control in the SAML pipeline. Disable DTDs, external entity resolution, entity expansion, and network access. Limit input size and decompressed size. Avoid changing signed bytes between verification and use, and read consuming data through the toolkit's validated accessors. Add schema validation as a structural filter, keep resource limits at the process level, and never let a message choose which schema or DTD to load.


## 9. Parser configuration across the stack

Every component that touches SAML XML needs the same hardening. The web framework may decode a form field. The SAML library parses the XML. A logging tool may parse it again for diagnostics. A debugging script may parse it a third time. If any one of those parsers resolves external entities, the attacker has a path around the others.

Inventory the parsers. Look for the standard library XML modules in Python, DOM or SAX builders in Java, `XmlReader` in .NET, and XML packages in Node.js. Check the defaults of each. A library that is safe by default may become unsafe when an application passes a flag such as `resolve_entities=True` or `huge_tree=True` for convenience. Reject any such change without a security review.

A single shared parser factory is a useful pattern. Build one hardened configuration at application startup and pass it to every component that parses XML. That removes the chance that one endpoint uses a permissive parser. The SAML library may manage its own parser internally; in that case verify its configuration from the documentation and keep the library patched.

Apply the same rules to schema loading and XSLT processing. Load schemas from local files under application control. Never use a schema location or stylesheet URL taken from the message. If XSLT is unavoidable, disable extension functions and run the processor without network access.

## 10. Resource limits and deployment controls

Parser hardening prevents XML-specific attacks, but general resource controls are still needed. Set a maximum HTTP request body size at the reverse proxy. Set a maximum decoded field length in the application. Set a maximum decompressed size for Redirect binding messages. These limits stop a large payload before it reaches the parser.

At the process level, set memory and CPU limits in the container or service manager. A crafted document that passes the parser's structural limits but still consumes significant CPU will then be contained. Add a request timeout so a slow parse cannot hold a worker indefinitely.

Egress filtering is the last layer. A parser that should never make a network request is simplest to protect by denying all outbound connections from the SP process except to explicitly required services. This stops blind XXE even if a future configuration mistake re-enables an entity resolver. It also limits the impact of other server-side request forgery paths in the application.

Run the service with a dedicated account that can read only the files it needs. A file-read flaw in a parser then exposes a small set of files. Avoid running the application as an administrator or root, and avoid mounting sensitive host directories into its container.

## 11. Canonicalization and byte preservation in practice

A frequent debugging mistake is to log the XML after pretty-printing it and then use that file for signature verification. Pretty printing changes whitespace between elements, and a digest computed over the formatted bytes will not match the original. The response looks correct to a human but fails verification.

Keep two distinct representations. The original decoded bytes are the evidence used for verification. The parsed tree is the source for application logic. If a human needs a readable view, produce a separate formatted copy for display and never feed it back into the verifier. Label it clearly as a display copy.

Namespace handling deserves similar care. Rebinding a prefix is legal XML and can change the textual form of an element without changing its namespace URI. Code that matches on a prefix such as `saml:` rather than the namespace URI can be fooled by a document that uses a different prefix. Use namespace-aware lookups everywhere, including in debugging scripts. The inspection helper in [[42-Assertion-Inspection]] uses this pattern.

Entity expansion interacts with canonicalization as well. If a parser expands an entity before verification, the bytes the verifier sees are not the bytes the signer signed. W3C guidance recommends returning the pre-digested data so the application can see exactly what was verified. A maintained toolkit handles this; a hand-written verifier often does not.

## 12. Testing parser hardening

Create three small documents in the lab. The first is a valid SAML response. The second adds a DTD with an external entity pointing to a harmless synthetic file. The third declares a nested entity that would expand to a large string. Parse each with the hardened configuration and confirm the first succeeds while the other two are rejected quickly.

Repeat the test with the toolkit's own path by posting the two hostile documents to the ACS endpoint. Confirm the SP rejects them before signature verification and logs a parse error. Confirm the synthetic file was not read, using a marker in the file that would appear in logs if it were. Record the results in the validation lab report.

Then check the resource limits. Send a message larger than the configured body limit and confirm the proxy or application rejects it before decoding. Send a Redirect-binding message that expands beyond the decompressed limit and confirm rejection. These checks prove that the limits are actually applied and not merely documented.


## 13. Parser safety in the broader application

SAML is not the only XML entry point in a typical application. A metadata import endpoint, a logging adapter, and an administrative upload feature may all parse XML. An attacker who cannot exploit the ACS parser may try one of the others. Apply the same hardened parser configuration across the whole codebase, and review any place that constructs a parser with custom flags. Search for parser constructors during code review rather than waiting for a finding.

Schema validation deserves a specific warning. A schema can contain imports that reference other schemas by URL. If the parser resolves them, a document can trigger outbound requests during validation even when entity resolution is disabled. Load a local, self-contained copy of the SAML schemas and disable remote schema resolution. Keep the schema files under version control so a change is reviewed.

Error handling from the parser should be uniform. A parse exception must produce a generic rejection and a private log entry. Detailed messages such as the name of an undeclared entity help an attacker tune a payload, and they are rarely needed by a user. Include a correlation identifier so support staff can find the event in the log without asking the user to repeat the login.

For teams using Java, the standard mitigation is to set parser features that disallow DOCTYPE declarations and disable external general and parameter entities. For .NET, set `DtdProcessing` to prohibit and remove the XML resolver. For Python, use `defusedxml` or an `lxml` parser with the flags shown earlier. The exact names differ, but the policy is the same. Verify the settings with a test payload after every dependency upgrade, because libraries can change defaults.

## 14. Measuring parser hardening

A control that is not measured tends to regress. Add a small automated test that posts a DTD-bearing document and an entity-expansion document to a test endpoint and asserts rejection. Run it in continuous integration. The test needs only tiny synthetic payloads and a harmless local path. It gives a fast signal if a dependency upgrade or a code change reintroduces a permissive parser.

Add a second test that verifies the signed bytes are not modified before verification. Capture a valid response, verify it, then verify a pretty-printed copy and confirm the copy fails. This is a useful reminder that formatting is not neutral for signed XML. Keep both tests in the lab repository so they can be run when the environment is rebuilt.

Record the results in the review notes with dates and library versions. When a future incident raises the question of whether parser hardening was in place, the test history answers it without guesswork.

## 15. Closing reminder

Parser hardening is quiet work. Nothing visible changes in the user interface when it is done correctly, and a failure is usually noticed only by an attacker or a thorough test. That makes it easy to deprioritise. Treat the parser as a first-class security control with tests, documentation, and review. It is the first component to touch every incoming SAML message, and a mistake there happens before every other control can run.

One more consideration for teams that process SAML in multiple languages. A microservice architecture may have a gateway that decodes the message, a validation service that verifies the signature, and an application that reads the attributes. Each service parses XML. The hardened configuration must travel with the code as a shared library or a documented standard, and a test should confirm it on every service. The weakest parser in the chain determines the security of the whole path.

When a service needs only a few values, consider extracting them from the already verified tree produced by the validation service rather than reparsing the original message. Passing a structured result between services removes one parse and one chance of divergence. If the message must be passed, preserve the original bytes and pass them unchanged, together with the identity of the verified node. Never pass a reserialised copy, because canonicalization and whitespace changes break the link to the signature.

A final practical rule for build pipelines: treat a parser configuration change as a security change. Require review and a test payload. A flag that seems harmless, such as enabling larger trees to accept a partner document, can reopen a denial-of-service path that was deliberately closed. The partner should fix its output instead. This is a small discipline that keeps the parser hardening from slowly eroding over time.
## References

- [OWASP XML External Entity Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [MITRE CWE-611: Improper Restriction of XML External Entity Reference](https://cwe.mitre.org/data/definitions/611.html) — MITRE. Accessed 2026-11-27.
- [W3C XML Signature Best Practices](https://www.w3.org/TR/xmldsig-bestpractices/) — W3C. 11 April 2013. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](http://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [lxml documentation](https://lxml.de/) — lxml project. Accessed 2026-11-27.
- [defusedxml documentation](https://defusedxml.readthedocs.io/) — defusedxml project. Accessed 2026-11-27.
- [python3-saml toolkit](https://github.com/SAML-Toolkits/python3-saml) — SAML-Toolkits. Accessed 2026-11-27.
- [OASIS SAML 2.0 Bindings](http://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
