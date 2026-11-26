---
title: RPC and SOAP
aliases:
  - Remote Procedure Call
  - Simple Object Access Protocol
tags:
  - web-security
  - api
  - soap
  - rpc
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# RPC and SOAP

> [!info]+ Key idea
>
> Remote procedure call (RPC) lets a program invoke a function on another machine as if it were local. SOAP is a formal RPC style that uses XML envelopes and strict contracts. These designs predate REST and remain common in enterprise and legacy systems. Their security risks come from complex XML parsing, verbose messages, and contracts that are easy to under-enforce.

## 1. Fundamentals: what RPC and SOAP are

A remote procedure call (RPC) is a programming technique where a program calls a function that runs in a different process or on a different computer. To the caller, the call looks like a normal local function call. The RPC system hides the network details. It packages the function name and arguments into a message, sends the message, and returns the result.

The idea is old. It appeared in distributed computing research in the 1970s and 1980s. A common early implementation was Open Network Computing RPC, used by network file systems. The appeal is obvious. A developer can split a program across machines without rewriting the logic.

Simple Object Access Protocol (SOAP) is one realisation of RPC for the web. SOAP was published as a World Wide Web Consortium (W3C) note in 1998 and later standardised. SOAP messages are XML documents. Every message has an envelope, an optional header, and a body. The body carries the call or the response.

SOAP is often confused with a web service itself. SOAP is only the message format. The description of operations uses Web Services Description Language (WSD). A directory can list services through Universal Description, Discovery and Integration (UDDI). These three pieces formed the early web services stack.

> [!note]+ Terminology
>
> RPC is a style of calling functions across a network. SOAP is an XML message format used for such calls. WSDL is a language that describes the operations, parameters, and types of a SOAP service. An envelope is the outer XML element of a SOAP message. A fault is a SOAP error response.

### 1.1 How SOAP differs from REST

REST, covered in [[REST-Architecture]], organises APIs around resources and HTTP methods. SOAP organises APIs around operations. A SOAP client does not send GET to a resource URI. It sends a POST to a single endpoint with an XML body that names the operation.

| Aspect | REST | SOAP |
|---|---|---|
| Unit of interaction | Resource | Operation |
| Message format | Usually JSON | XML envelope |
| Contract language | OpenAPI or informal | WSDL, formal and strict |
| HTTP use | Methods and status codes carry meaning | Mostly POST with SOAP faults |
| Tooling | Lightweight, human-readable | Generated proxies and enterprise tools |

SOAP is stricter and more verbose. In exchange it offers formal contracts, built-in error semantics, and standards for message-level security and reliability. Some industries, such as banking and healthcare, still use SOAP heavily.

### 1.2 Why SOAP still matters for security

A security professional may meet SOAP in three situations. A legacy application exposes SOAP endpoints. An enterprise service bus routes SOAP messages. A migration project converts SOAP services to REST. In each case the old endpoint often has weaker controls than the modern one. Attackers look for the forgotten SOAP service that still accepts unauthenticated calls. This is an inventory problem, covered in [[API9-2023-Improper-Inventory-Management]].

## 2. Architecture and technical internals

### 2.1 The SOAP message structure

A SOAP message is an XML document with a fixed structure.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope">
  <soap:Header>
    <auth:Token xmlns:auth="http://example.local/auth">dummy-token</auth:Token>
  </soap:Header>
  <soap:Body>
    <m:GetBalance xmlns:m="http://example.local/bank">
      <m:account>1001</m:account>
    </m:GetBalance>
  </soap:Body>
</soap:Envelope>
```

This example shows the four parts. The XML declaration states the version and encoding. The `Envelope` element is the root. The `Header` carries metadata such as a token. The `Body` carries the operation `GetBalance` with an account parameter. The namespace prefixes keep element names unambiguous.

Security implications follow from the structure. The header is a common place for credentials, and a parser that ignores the header may skip authentication. XML namespaces must be handled correctly, or an attacker can craft an element that one parser reads and another ignores. This class of problem is called parser differential, covered in [[Parser-Differential-Behavior]].

> [!warning]+ XML parsing risk
>
> XML supports document type definitions (DTDs), which can declare entities that expand into other text. An external entity can make the parser read a local file or fetch a remote address. This is XML external entity (XXE) processing. The note [[XML-External-Entity]] explains the attack and the note [[XML-Parser-Configuration]] explains the safe configuration. Never enable DTD processing on an untrusted SOAP message.

### 2.2 WSDL and the contract

Web Services Description Language (WSDL) is an XML language that describes a SOAP service. It lists the operations, the input and output messages, the data types, and the network address. Tools read a WSDL document and generate client code automatically.

A WSDL file is valuable to an attacker because it maps the whole attack surface. A public WSDL tells an attacker every operation and parameter. Many teams hide the WSDL from production, but a service that accepts SOAP calls can still be probed. Hiding documentation is not authorization. The secure approach is to enforce controls on each operation regardless of documentation visibility.

### 2.3 RPC wire formats beyond SOAP

Not all RPC uses XML. Modern RPC frameworks use binary formats and HTTP/2. The most prominent web example is gRPC, covered in [[gRPC-Fundamentals]]. Classic forms include Java Remote Method Invocation and Distributed Component Object Model. Each uses a stub on the client that serializes arguments and a skeleton on the server that deserializes them.

The general RPC flow is:

```mermaid
flowchart LR
  A["Client calls local stub"] --> B["Stub serializes arguments"]
  B --> C["Network sends message"]
  C --> D["Server skeleton deserializes"]
  D --> E["Server executes function"]
  E --> F["Server serializes result"]
  F --> G["Client stub returns result"]
```

The figure shows that the network crosses between serialization and deserialization. Anything the attacker controls in the message becomes input to the server function. Deserialization must therefore be safe and bounded. Insecure deserialization is a serious flaw, covered in [[Insecure-Deserialization]].

### 2.4 SOAP faults and error handling

A SOAP fault is the error response. It contains a fault code, a fault string, and an optional detail element. A verbose fault string can reveal stack traces, database errors, or internal paths. The secure approach is to return a generic fault to the client and write the detail to a private log. The note [[API-Error-Handling]] explains the general rule.

## 3. Security analysis

### 3.1 Attack surface

The SOAP attack surface has several distinctive parts.

- The XML parser, which can be attacked with external entities, entity expansion, and malformed documents.
- The envelope processing, which may trust headers that the client controls.
- The operation dispatcher, which selects a function based on a name in the message.
- The WSDL document, which reveals the full set of operations.
- The generated code, which may contain old dependencies with known flaws.

An attacker sends a carefully crafted XML message to the single SOAP endpoint and lets the dispatcher select an operation. If authentication is enforced only at the transport layer or only for some operations, the attacker can reach the unprotected ones.

### 3.2 Root causes

SOAP failures usually trace to one of four causes.

1. Parser configuration allows DTDs or external entities. This enables XXE and file disclosure.
2. The service trusts header values for identity. A client can inject a fake token element.
3. The service exposes every operation in the WSDL without per-operation authorization.
4. Verbose faults leak internal detail.

Each cause has a direct control: harden the parser, verify credentials from a trusted source, authorize each operation, and return generic faults.

### 3.3 Impact

XXE can read local files such as configuration with credentials, or perform network requests to internal services. Fake identity headers can grant administrative operations. Verbose faults help an attacker map the backend. In a legacy system these flaws often go unnoticed because the interface is not a browser page.

> [!important]+ Verified standards note
>
> The OWASP API Security Top 10 2023 includes API7 Server Side Request Forgery. XML external entities can drive server-side requests, so an XXE that reaches an internal address also relates to that category. In the OWASP Top 10 2025, SSRF is not a standalone category. It was A10 in 2021 and is now folded into A01 Broken Access Control. Use the 2023 API list when writing about APIs and the 2025 web list when writing about web applications.

### 3.4 Detection and prevention

Detection includes logging every SOAP operation name, monitoring for malformed XML, and alerting on external entity resolution attempts. Prevention follows these steps.

1. Disable DTD processing and external entity resolution in the XML parser.
2. Limit message size and nesting depth to resist entity expansion attacks.
3. Verify authentication from a signed token, not from an untrusted header value.
4. Authorize each operation against the authenticated identity.
5. Return generic SOAP faults and log details privately.
6. Remove or protect WSDL exposure in production.
7. Patch the XML library and generated dependencies.

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Vulnerable XML parsing in Python and the secure version

The vulnerable snippet uses a parser with entity resolution enabled.

```python
# INSECURE: resolves external entities from untrusted XML
from xml.etree import ElementTree as ET

def parse_soap(xml_text):
    root = ET.fromstring(xml_text)
    return root.find('.//account').text
```

Different Python XML libraries have different defaults, and some older configurations allow entity expansion. The security problem is that a crafted document can make the parser read a local file through an entity reference. The fix is to use a hardened parser library and disable dangerous features explicitly.

```python
# SECURE: defusedxml blocks entity expansion by default
from defusedxml.ElementTree import fromstring

def parse_soap_secure(xml_text):
    root = fromstring(xml_text)
    node = root.find('.//{http://example.local/bank}account')
    return node.text if node is not None else None
```

This version uses `defusedxml`, a library designed to reject malicious XML constructs. It also uses a namespace-qualified element name so that an attacker cannot supply a look-alike element without the correct namespace. The dependency is installed with `pip install defusedxml` inside a local virtual environment. A common error is keeping the standard library import alongside the hardened one. Remove the insecure parser from the code path.

### 4.2 A SOAP endpoint in Django REST Framework with hardened parsing

Django does not include SOAP support by default. A common approach is to parse the envelope manually and dispatch operations with an explicit permission check.

```python
from django.http import HttpResponse, JsonResponse
from django.views.decorators.csrf import csrf_exempt
from defusedxml.ElementTree import fromstring

OP_NS = '{http://example.local/bank}'

@csrf_exempt
def soap_endpoint(request):
    if request.method != 'POST':
        return HttpResponse(status=405)
    root = fromstring(request.body)
    body = root.find('{http://www.w3.org/2003/05/soap-envelope}Body')
    if body is None:
        return JsonResponse({'error': 'invalid envelope'}, status=400)
    operation = body.find(OP_NS + 'GetBalance')
    if operation is None:
        return JsonResponse({'error': 'unsupported operation'}, status=404)
    if not request.user.is_authenticated:
        return JsonResponse({'error': 'unauthorized'}, status=401)
    account = operation.find(OP_NS + 'account')
    if account is None or not account.text.isdigit():
        return JsonResponse({'error': 'invalid input'}, status=400)
    if not owns_account(request.user, account.text):
        return JsonResponse({'error': 'not found'}, status=404)
    return JsonResponse({'balance': 100})
```

This view enforces method, parses safely, checks the operation, authenticates, validates the parameter, and authorizes the account. The `@csrf_exempt` decorator is shown because SOAP clients do not send cross-site request forgery tokens, but this makes the authentication check essential. Authentication must rely on a verified mechanism such as a signed token, not on the XML header. The illustrative response for a valid call is `{"balance":100}`. This output is not captured evidence.

### 4.3 An Express.js SOAP dispatch with role checks

```javascript
const express = require('express');
const { parseXml } = require('./safeXml'); // hardened parser wrapper
const app = express();

app.use(express.text({ type: 'application/soap+xml', limit: '64kb' }));

const handlers = {
  GetBalance: (params, user) => {
    if (!ownsAccount(user, params.account)) throw new Error('forbidden');
    return { balance: 100 };
  },
  DeleteAccount: (params, user) => {
    if (user.role !== 'admin') throw new Error('forbidden');
    return { deleted: true };
  }
};

app.post('/soap', (req, res) => {
  const msg = parseXml(req.body);
  const op = msg.operation;
  const fn = handlers[op];
  if (!fn) return res.status(404).json({ error: 'unsupported operation' });
  try {
    const result = fn(msg.params, req.user);
    res.json(result);
  } catch (e) {
    res.status(403).json({ error: 'forbidden' });
  }
});

app.listen(3000, '127.0.0.1');
```

This code uses a dispatch table where each operation has its own authorization check. The request body is limited to 64 kilobytes, which bounds parser work. The `parseXml` wrapper must disable DTDs and external entities. The `req.user` object must be set by authentication middleware before this handler. An insecure alternative would call handlers with no user and no role check, allowing any client to delete an account. The secure version prevents that.

## 5. Advanced topics

### 5.1 WS-Security and message-level protection

WS-Security is a standard that puts security information inside the SOAP header. It supports signatures that cover parts of the message and encrypted tokens. This differs from transport security, which protects the whole connection. Message-level security can survive hops through intermediaries that terminate TLS. The cost is complexity. Misconfigured WS-Security is a common source of vulnerabilities because signature verification may cover only part of the message. The note [[API-TLS]] explains transport protection.

### 5.2 Migration from SOAP to REST

Organizations often expose both SOAP and REST during migration. The safest plan is to enforce the same authorization rules in both, then retire SOAP completely. Leaving a SOAP endpoint alive creates a shadow API. An attacker will find the old endpoint because it lacks the controls added to the new one. The note [[API-Inventory-and-Shadow-APIs]] explains how to track and remove forgotten interfaces.

### 5.3 XML parser hardening as a defence in depth

Hardening the parser is necessary but not sufficient. The application must still validate values, authorize operations, and limit resource use. A hardened parser stops entity attacks but does not stop an attacker from calling `DeleteAccount` as a normal user. Defence in depth means each layer assumes the layer above it has failed.

### 5.4 Research and current practice

Research on SOAP security focuses on XML parser defaults, signature wrapping attacks, and the gap between WSDL contracts and runtime behaviour. Signature wrapping places a signed element in a header while the attacker modifies the operation in the body. A service that verifies the signature but processes the wrong element is vulnerable. The mitigation is to verify that the signed element is the one used by the application. This class of bug is a form of parser differential and is covered in [[Parser-Differential-Behavior]].

> [!important]+ Key takeaway
>
> RPC hides the network behind a function call. SOAP implements RPC with XML envelopes and strict WSDL contracts. The main risks are dangerous XML parsing, trust in client-supplied headers, missing per-operation authorization, and verbose faults. The controls are a hardened parser, verified credentials, operation-by-operation authorization, generic errors, and a complete inventory. Legacy SOAP endpoints deserve the same scrutiny as modern REST APIs.

## 6. Summary

Remote procedure call lets a program invoke a function on another machine. SOAP is an XML-based RPC format with an envelope, header, body, and WSDL contract. It remains in enterprise and legacy systems. Its security risks come from XML external entities, entity expansion, fake headers, broad operation exposure, and detailed faults. Defences include `defusedxml` or equivalent parser hardening, message size limits, namespace-aware parsing, per-operation authorization, and generic error responses. FastAPI and Django examples show how to validate and authorize at the dispatch boundary. Modern gRPC is a binary RPC alternative covered in a separate note.

## 7. Extended analysis: message security and legacy integration

SOAP remains in use because it offers standards that REST does not bundle. WS-Security defines how to place signatures and encrypted tokens inside a message header. WS-ReliableMessaging defines acknowledgements and retries. WS-Addressing carries routing data in the header instead of the transport. These standards were designed for environments where a message crosses several intermediaries and the transport connection does not remain trusted end to end. Understanding them helps a defender judge whether a legacy service is reasonably protected or merely complicated.

Message-level security differs from transport security. Transport Layer Security protects the connection between two adjacent hops. If a gateway terminates TLS and forwards a message over a second connection, the gateway sees the plaintext. A signature inside the SOAP header travels with the message and survives the hop. This is useful when an intermediary must be able to route a message but must not change its content. The note [[API-TLS]] explains transport protection. The trade-off is complexity. A signature must cover the exact element the application processes, or an attacker can swap elements.

A signature wrapping attack places a correctly signed element in the header while the application processes a different element in the body. The verifier finds a valid signature and reports success. The application then acts on unsigned data. The mitigation is to bind the verified element to the element used by business logic. A developer should verify that the identifier inside the signed element matches the identifier passed to the operation. This class of flaw is related to parser differential, covered in [[Parser-Differential-Behavior]].

> [!warning]+ Legacy integration risk
>
> A migration often leaves both SOAP and REST endpoints active. If the new REST endpoint receives all the security fixes and the old SOAP endpoint does not, an attacker will use SOAP. The old endpoint is a shadow API. The note [[API-Inventory-and-Shadow-APIs]] explains how to find and retire it.

A practical integration test exercises the single SOAP endpoint with several messages. The following commands use a local server bound to the loopback address and a file containing a sample envelope.

```bash
curl -i -X POST -H "Content-Type: application/soap+xml" --data-binary @balance.xml http://127.0.0.1:8000/soap
curl -i -X POST -H "Content-Type: application/soap+xml" --data-binary @doctype.xml http://127.0.0.1:8000/soap
curl -i -X POST -H "Content-Type: application/soap+xml" --data-binary @unknown-op.xml http://127.0.0.1:8000/soap
```

The first command sends a valid balance request. The second sends a document containing a document type declaration with an external entity. The third sends a request for an operation that does not exist. The `-i` flag shows response headers, and `--data-binary` preserves the exact bytes of the file. Illustrative outcomes are a JSON balance response, a 400 rejection for the doctype document, and a 404 for the unknown operation. These outcomes are not captured evidence. Verify them against the local service.

The sample envelope used earlier in this note carries a token in a custom header element. A developer must not treat that element as proof of identity. A client can write any value there. The token must be a signed credential verified by trusted code. If the service uses WS-Security, the signature must cover the token and the operation. If it uses a simpler scheme, the token belongs in the HTTP `Authorization` header where framework middleware can verify it before XML parsing. Verifying before parsing is preferable because it avoids parser work for unauthenticated requests.

A further concern is operation dispatch. A service that selects a function from a name in the XML body must map that name through an allowlist. A dynamic lookup based on raw text can reach helper functions that were never intended as operations. The Express.js example earlier used a dispatch table for this reason. The same pattern applies in Java and .NET services. Each entry in the table should declare its own permission requirement.

| Control | Implemented where | Failure if omitted |
|---|---|---|
| DTD and entity disabled | XML parser configuration | File disclosure and entity expansion |
| Namespace-aware element matching | Parsing and dispatch | Look-alike elements bypass checks |
| Operation allowlist | Dispatch layer | Unexpected functions become callable |
| Per-operation permission | Each handler or policy layer | Privilege escalation |
| Signed credential verification | Middleware before parsing | Impersonation |
| Generic fault response | Exception handler | Internal structure disclosure |

Defence in depth is the theme. A hardened parser does not stop an unauthorized operation. A permission check does not stop entity expansion. Each control addresses one failure mode, and all of them must be present. A team that inherits a SOAP service should audit each row of this table before assuming the service is safe because it is old or internal.

The long-term answer is usually retirement. SOAP services were often built before current API security practices. They may depend on unmaintained libraries and custom parsing code. Keeping one alive for a single client can expose the whole organisation. Measure usage, plan migration, and remove the endpoint when the last client has moved. Until then, apply the controls described here and include the endpoint in the inventory and in automated tests.

## References

- [SOAP 1.2 Part 1: Messaging Framework - W3C](https://www.w3.org/TR/soap12-part1/) - World Wide Web Consortium. 2007. Accessed 2026-11-26.
- [Web Services Description Language 1.1 - W3C](https://www.w3.org/TR/wsdl) - World Wide Web Consortium. 2001. Accessed 2026-11-26.
- [OWASP XML External Entity Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [defusedxml documentation](https://github.com/tiran/defusedxml) - defusedxml project. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/) - OWASP. 2023. Accessed 2026-11-26.
- [WS-Security 1.1.1 - OASIS](https://docs.oasis-open.org/wss-m/wss/v1.1.1/wss-v1.1.1-os.html) - Organization for the Advancement of Structured Information Standards. Accessed 2026-11-26.
- [Express.js documentation](https://expressjs.com/) - Express.js project. Accessed 2026-11-26.
- [CWE-611: Improper Restriction of XML External Entity Reference](https://cwe.mitre.org/data/definitions/611.html) - MITRE. Accessed 2026-11-26.
