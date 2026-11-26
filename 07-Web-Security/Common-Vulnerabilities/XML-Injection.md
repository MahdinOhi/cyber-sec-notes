---
title: XML Injection
aliases:
  - XMLi
  - XML Data Injection
tags:
  - web-security
  - injection
  - xml
  - parser
  - owasp-a05
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# XML Injection

> [!info]+ Key idea
>
> XML injection happens when untrusted text is placed into an XML document so that it becomes markup instead of content. The attacker can add elements or attributes. The fix is to use a real XML builder and to configure parsers safely.

## 1. Fundamentals

XML stands for Extensible Markup Language. It is a text format for structured data. An XML document is a tree of elements. Each element has a name, attributes, and content. Applications exchange XML between systems and use it for configuration.

XML injection is the abuse of that structure. If an application writes user input into XML by string concatenation, the input can include tags. The parser then sees those tags as part of the document. The attacker can add new elements, change attributes, or break the document.

This note focuses on injection into XML structure. A related but different flaw is the XML external entity attack, covered in [[XML-External-Entity]]. That flaw makes the parser read files or network resources. Both deserve attention. Both are prevented by safe parser and builder use.

### 1.1 Comparison with SQL injection

The two families share a pattern but differ in effect.

| Property | SQL injection | XML injection |
|---|---|---|
| Target | Database statement | Document structure |
| Attacker adds | SQL syntax | Markup and entities |
| Interpreter | Database parser | XML parser |
| Common result | Extra rows | Extra elements or attributes |
| Primary fix | Bound parameters | Builder and hardened parser |

Both flaws arise at a trust boundary. Both are fixed by letting a library own the grammar.

### 1.2 Content versus markup

An XML document distinguishes content from markup. Markup is written with angle brackets and attribute quotes. Content is the text between tags. A developer usually intends user input to be content. If the input is joined into the document text, the attacker can supply markup. The parser cannot tell who wrote it.

The difference matters in practice. A search term containing the less-than sign should appear as text. If it is inserted raw, it starts an element. The document changes shape. Downstream systems that read the document see different data.

### 1.3 A short history

XML was widely adopted in the late 1990s and 2000s for data exchange. Early integrations often built XML documents by joining strings. Security researchers showed that this allowed structure injection and external entity attacks. Modern libraries provide builders that escape content. The pattern persists in hand-written integrations and legacy code.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy data. Do not test against any system you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 How an XML parser reads a document

An XML parser reads text and builds a tree. It recognises tags, attributes, entities, and declarations. It enforces rules such as matching opening and closing tags. A well-formed document follows those rules. A malformed document produces an error.

When input is inserted raw, the parser treats attacker text as part of the document grammar. A quoted attribute can be ended early. An element can be closed and a new one opened. A comment can hide the rest of the intended content. Each of these changes the tree.

### 2.2 Special characters

| Character | Meaning in XML |
|---|---|
| Less-than | Starts an element or tag |
| Greater-than | Ends a tag |
| Ampersand | Starts an entity reference |
| Double quote | Delimits an attribute value |
| Single quote | Delimits an attribute value |
| Exclamation and dashes | Start a comment or declaration |

A correct builder escapes these characters in content and attribute values. The parser then reads them as literal text.

The ampersand deserves special care. It introduces entity references such as `&amp;` and numeric character references. An attacker can use an entity to smuggle a character past a simple filter. A builder handles this by escaping the ampersand itself. A parser that resolves entities can also be tricked into reading external resources. Both sides of the exchange need care.

Document type declarations define entities. A document can declare an entity that points to a local path. When the parser expands it, file content appears in the tree. This is the external entity attack. Disable entity resolution for any document that came from outside the trust boundary.

### 2.3 Request and response flow

The application receives a request. It builds an XML document from request values. It sends the document to another system. That system parses it and acts on the data.

```mermaid
flowchart TD
    A["Browser sends value"] --> B["Application builds XML by string join"]
    B --> C["XML document with attacker markup"]
    C --> D["Downstream system parses document"]
    D --> E["Parsed tree drives behaviour"]
    B -. "Injection point" .-> F["Attacker text becomes markup"]
    F --> D
```

The injection point is the document construction step. A real builder removes the attacker's ability to add markup.

### 2.4 Vulnerable and secure code in Python

The example uses `xml.etree.ElementTree`, part of the Python standard library.

```python
# Label: deliberately vulnerable XML construction, lab use only.
def vulnerable_xml(name, note):
    return (
        "<note><name>" + name + "</name>"
        "<body>" + note + "</body></note>"
    )

# Label: secure XML construction with a real builder.
import xml.etree.ElementTree as ET

def secure_xml(name, note):
    if not isinstance(name, str) or not isinstance(note, str):
        raise ValueError("values must be strings")
    root = ET.Element("note")
    ET.SubElement(root, "name").text = name
    ET.SubElement(root, "body").text = note
    return ET.tostring(root, encoding="unicode")
```

The vulnerable function joins strings. A value containing a tag changes the document. The secure function creates elements and sets their text. The builder escapes special characters. The output always has the intended structure.

### 2.5 Secure parsing

Building safely is only half the task. Parsing must be safe too.

```python
# Label: safe parser configuration using defusedxml.
from defusedxml.ElementTree import fromstring

def parse_safely(xml_text):
    # defusedxml rejects entity expansion and external references.
    return fromstring(xml_text)
```

The standard library parser may resolve entities. The `defusedxml` package is designed to avoid that class of attack. Use it for untrusted XML. See [[XML-External-Entity]] for the full explanation.

### 2.6 Node.js example

A JavaScript application can use a builder library.

```javascript
// Label: deliberately vulnerable JavaScript XML construction, lab use only.
function vulnerableXml(name) {
  return "<note><name>" + name + "</name></note>";
}

// Label: secure JavaScript XML construction with escaping.
function escapeXml(value) {
  return String(value)
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;")
    .replace(/'/g, "&apos;");
}

function secureXml(name) {
  if (typeof name !== "string" || name.length > 128) {
    throw new Error("invalid name");
  }
  return "<note><name>" + escapeXml(name) + "</name></note>";
}
```

The secure version escapes all five characters. In production, prefer a maintained XML builder instead of a handwritten escape. The helper is shown to explain what a builder does internally.

### 2.7 Django context

A Django application may generate XML for an API or an integration. Use a serializer or a builder from the framework or a trusted library. Do not render XML through a template with raw string substitution unless the template engine escapes by default for that context. Template escaping rules differ between HTML and XML.

## 3. Security analysis

### 3.1 Root cause

The root cause is treating a data value as document markup. A builder keeps content and markup separate. A safe parser prevents a malicious document from triggering side effects.

### 3.2 Affected component

The affected components are the XML generator and the XML parser. Integrations with payment systems, identity providers, and legacy enterprise services often use XML. Each boundary is a place where injection can occur.

### 3.3 Prerequisites

The attacker needs input that reaches document construction or a parser that receives untrusted XML. The downstream system must act on the parsed data. The impact depends on what that system does.

### 3.4 Impact

The impact includes data manipulation, authentication bypass in downstream systems, and disclosure through external entities. An injected element can change a role or price. A broken document can cause denial of service. An external entity can expose local files.

A subtle impact is audit corruption. If logs are written as XML, an injected element can forge log entries. This is a form of [[Log-Injection]] that crosses into the XML domain. Use structured logging libraries that escape values. Do not build log XML with strings.

### 3.5 Detection

Static analysis flags string-built XML. Code review finds parsers without hardened configuration. Dynamic testing sends a value containing a tag and inspects the generated document. Runtime detection watches for parse errors and unusual entity references.

> [!note]+ Illustrative document
>
> Any XML shown in examples is illustrative. It was not captured from a live system.

## 4. Prevention and mitigation

### 4.1 Primary control

Use a real XML builder. Set values through APIs that escape content. Never join request data into XML text. For parsing, use a library that disables entity expansion and external references.

### 4.2 Validation

Validate input shape before use. Reject values that contain XML syntax if they are not needed. Length limits reduce the risk of resource exhaustion. Validation supports the primary control.

### 4.3 Secondary controls

- Limit document size and depth.
- Disable network access during parsing.
- Hide parser errors from users.
- Apply least privilege to files the parser can read.
- Keep libraries patched.

### 4.4 Common mistakes

A common mistake is to escape ampersand but forget quotes in attributes. Another is to trust XML because it comes from an internal partner. A third is to use a default parser with entity resolution enabled. Harden every parser that touches untrusted input.

## 5. Practical implementation in the lab

### 5.1 Environment

Create a local Python project with `lxml` and `defusedxml`. Run any service on `127.0.0.1`. Use dummy values only. Record library versions.

```bash
python3 -m pip install lxml defusedxml
```

This command installs the XML libraries in the lab environment. Run it inside a virtual environment. Check the installed versions and record them.

### 5.2 Observing a normal document

Call the secure builder with dummy values and record the output.

```python
# Label: local lab demonstration call.
print(secure_xml("alice", "dummy note"))
```

Expected illustrative output:

```xml
<note><name>alice</name><body>dummy note</body></note>
```

This output is illustrative. It was not captured from a live run.

### 5.3 Testing the structure boundary

In your own lab, pass a value containing a tag to both builders. Compare the generated documents. The vulnerable builder should produce extra structure. The secure builder should keep the value as text. Record both documents.

### 5.4 Verifying safe parsing

Parse a document containing an entity reference with the safe parser. Confirm it is rejected. Confirm the application returns a generic error. Do not allow the parser to read local files.

### 5.5 Verification checklist

1. Confirm no XML is built by string concatenation.
2. Confirm a builder sets text through an API.
3. Confirm parsers disable entities and external references.
4. Confirm input is validated.
5. Confirm errors are generic.

### 5.6 Troubleshooting the lab

- If the builder escapes correctly, confirm you are calling the secure function.
- If the safe parser rejects valid documents, check the document for undeclared entities.
- If output differs, compare library versions.
- If a service is unreachable, confirm the loopback address.

## 6. Advanced topics

### 6.1 XML signature wrapping

Some systems sign XML documents. An attacker can add a second element with the same identifier so that the signature appears valid but the application reads the attacker's element. Defend by validating the exact structure and by using libraries that expose which node was signed. This is an advanced integration risk.

### 6.2 Parser differentials

Two systems may parse the same document differently. A firewall may see one structure while the application sees another. This is a parser differential. Avoid it by using the same parser at every boundary and by rejecting ambiguous documents. See [[Parser-Differential-Behavior]].

### 6.3 Relationship to XPath injection

XML injection changes the document. XPath injection changes the query over the document. Both can occur in the same application. Secure builders and safe XPath variables together close both paths. See [[XPath-Injection]].

### 6.4 Secure development practices

Add a lint rule that flags string-built XML. Centralize XML generation in one module. Write tests that pass markup characters to every field. Configure parsers once in a shared factory. Train reviewers to check both generation and parsing.

### 6.5 Defense in depth summary

Use builders and hardened parsers as the primary controls. Add validation, size limits, and monitoring. Only the builder and parser controls remove the root cause.

XML injection belongs to the A05 Injection category in the OWASP Top 10 2025. Read [[A05-2025-Injection]] for the category context. Parser misconfiguration also appears in other categories because it affects integrity and availability.

### 6.6 Building XML safely in detail

A builder works because it owns the grammar. When you set an element's text, the builder scans the value for characters that have meaning. It replaces them with entity references. An ampersand becomes `&amp;`. A less-than sign becomes `&lt;`. The parser later converts them back to literal characters. The tree keeps the shape the developer intended.

Attribute values need slightly different handling because quotes delimit them. A builder escapes quotes inside attribute values. A handwritten escape that handles only text characters will break attributes. This is another reason to prefer a library.

Namespaces add another layer. An XML namespace binds a prefix to a URI. A builder can create elements in the correct namespace. String concatenation cannot. A downstream system may reject a document with the wrong namespace. Use builder APIs that accept a namespace argument.

### 6.7 Downstream impact scenarios

Consider a service that receives an XML order. A customer field is inserted raw into the document. An attacker supplies text that closes the customer element and adds a new element for a discount. The downstream system parses both elements and applies the discount. The application never intended to expose a discount field, but the document grammar allowed it.

A second scenario involves an identity integration. A role element is built from a request value. An attacker changes the role to administrator. The downstream system trusts the XML because it arrives from an internal network. The attacker gains privileges. This shows why internal integrations still need input validation.

A third scenario involves configuration. An application writes user preferences to an XML file. An injected element changes a feature flag. On the next restart the feature is enabled. The change persists because it was written to disk. Validate values before they are persisted.

### 6.8 Parser hardening checklist

Use a parser library that disables dangerous features. Disable general entity expansion. Disable external general entities. Disable external parameter entities. Disable XInclude processing. Set a maximum document size. Set a maximum element depth. Reject documents with a document type declaration if the application does not need one. These settings are documented by each library. Apply them in a shared factory so no handler can forget.

### 6.9 Testing matrix

Use a small matrix when testing your own generator and parser.

| Input | Expected secure result |
|---|---|
| Plain text | Escaped and preserved as content |
| Less-than sign | Escaped, no new element |
| Ampersand | Escaped, no entity created |
| Quote in attribute | Escaped, attribute stays intact |
| Entity reference | Rejected or treated as text |
| Very large document | Rejected by size limit |

Record the generated document for each case. Confirm the parsed tree has the intended shape. Any extra element or attribute is a defect.

### 6.10 Incident response considerations

When XML injection is suspected, review both the generator and the parser. Look for logs with parse errors from the affected source. Check downstream records for unexpected values. A discount that was never offered or a role that changed without an audit event can indicate an attack. Preserve the original documents as evidence. Sanitize them before sharing because they may contain secrets.

## 7. Summary

XML injection turns input into markup. It can change downstream data and enable entity attacks. Use a real builder and a hardened parser. Validate input and limit document size. Test only in a local lab.

> [!important]+ Key takeaway
>
> Never build XML with string concatenation. Set values through a builder and disable entity resolution when parsing untrusted documents.

## 8. Operational Notes

### 8.1 Parser factory pattern

Create one parser configuration for the whole application. Disable entity expansion and external references there. Every handler uses the same factory. A developer cannot forget a setting when the choice is centralised.

### 8.2 Ingest validation

Validate document shape at the boundary. Reject unexpected elements. Limit size and depth. A smaller accepted set reduces the surface for both injection and denial of service.

### 8.3 Lab evidence

Record the builder API, the parser configuration, and the allowlist. State that documents are illustrative if you did not capture them.

## 9. Deployment Checklist

1. Confirm every XML document is produced by a builder and never by string concatenation.
2. Confirm every element value is set through a text API that escapes special characters.
3. Confirm attribute values are set through an API that handles quotes correctly.
4. Confirm the application does not need namespaces before disabling foreign content.
5. Confirm every parser used on untrusted input disables entity expansion.
6. Confirm external general entities and external parameter entities are disabled.
7. Confirm XInclude processing is disabled unless a feature requires it.
8. Confirm a maximum document size is configured at the boundary.
9. Confirm a maximum element depth is configured to limit nesting attacks.
10. Confirm documents with a declaration are handled explicitly and consistently.
11. Confirm parser errors are logged privately and returned to users as generic messages.
12. Confirm the same parser configuration is used in every service that handles XML.
13. Confirm a regression test passes markup characters through every input field.
14. Confirm the test inspects the parsed tree and not only the serialised string.
15. Confirm the builder and parser libraries appear in the dependency scanner.
16. Confirm the team receives advisories for both libraries.
17. Confirm the lab records the library versions and the exact configuration.
18. Confirm no cached document from before a fix is served to users.

## References

- [OWASP XML External Entity (XXE) Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [W3C Extensible Markup Language (XML) 1.0](https://www.w3.org/TR/xml/) — W3C. Version: 1.0 Fifth Edition. Accessed 2026-11-26.
- [Python xml.etree.ElementTree documentation](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation. Version: 3.x. Accessed 2026-11-26.
- [defusedxml documentation](https://defusedxml.readthedocs.io/en/latest/) — defusedxml project. Version: current. Accessed 2026-11-26.
- [OWASP A05:2025 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. Version: 2025. Accessed 2026-11-26.
- [CWE-91: XML Injection](https://cwe.mitre.org/data/definitions/91.html) — MITRE. Version: current. Accessed 2026-11-26.
