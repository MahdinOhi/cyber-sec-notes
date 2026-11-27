---
title: Bindings, Protocol, and Profiles
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - bindings
  - protocol
  - profiles
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Core
  - OASIS SAML 2.0 Bindings
  - OASIS SAML 2.0 Profiles
---

# Bindings, Protocol, and Profiles

> [!info]+ Key idea
>
> SAML separates what is said from how it is carried. The protocol defines the XML messages, a binding defines the transport, and a profile defines the sequence of messages for a use case.

New learners often mix up three SAML words: protocol, binding, and profile. The confusion leads to wrong implementation choices. For example, a developer may look for a "POST protocol" when they actually mean the HTTP POST binding used by the Web Browser SSO profile. This note separates the concepts and shows how they combine.

## 1. Why SAML is layered

SAML 2.0 was designed as a set of reusable parts. The same `AuthnRequest` message can travel in a URL or in a form field. The same assertion can be used for browser SSO or for a query. Layering makes that possible.

The layers are conceptually stacked.

```mermaid
flowchart TD
  A["Assertion: the facts"] --> B["Protocol: the message envelope"]
  B --> C["Binding: the transport mapping"]
  C --> D["Profile: the agreed message sequence"]
  E["Metadata: endpoints and keys"] --> C
```

The assertion is the payload. The protocol wraps it in a request or response. The binding puts the message on a transport. The profile says which messages to send and when. Metadata supplies the addresses and keys that make the transport usable.

## 2. The protocol layer

The SAML protocol defines XML message types. All requests derive from `RequestAbstractType`. All responses derive from `StatusResponseType`. The schema confirms the following common messages.

| Message | Direction | Purpose |
|---|---|---|
| `AuthnRequest` | SP to IdP | Ask the IdP to authenticate a subject |
| `Response` | IdP to SP | Carry status and assertions |
| `LogoutRequest` | Either party | Ask to terminate a session |
| `LogoutResponse` | Either party | Report the result of a logout |
| `ArtifactResolve` | Receiver to sender | Ask for the message behind an artifact |
| `ArtifactResponse` | Sender to receiver | Carry the resolved message |
| `AttributeQuery` | Requester to authority | Ask for attributes about a subject |
| `AuthnQuery` | Requester to authority | Ask for authentication statements |
| `AuthzDecisionQuery` | Requester to PDP | Ask for an authorization decision |
| `ManageNameIDRequest` | Either party | Change or terminate an identifier |
| `NameIDMappingRequest` | Requester to IdP | Translate one identifier to another |

Every request has `ID`, `Version`, and `IssueInstant`. A response has those plus `InResponseTo` and a `Status`. The `Status` element contains a `StatusCode` with a `Value` attribute. The top-level values are `Success`, `Requester`, `Responder`, and `VersionMismatch`, all in the `urn:oasis:names:tc:SAML:2.0:status:` namespace.

The protocol says nothing about HTTP. It only defines XML structures. That is the job of a binding.

> [!note]+ Namespace matters
>
> The protocol elements use `urn:oasis:names:tc:SAML:2.0:protocol`. Assertion elements use `urn:oasis:names:tc:SAML:2.0:assertion`. Metadata uses `urn:oasis:names:tc:SAML:2.0:metadata`. Mixing these namespaces produces XML that no compliant software will accept.

## 3. The binding layer

A binding defines how a SAML message is mapped onto a communication protocol. The SAML 2.0 bindings specification defines several.

### 3.1 HTTP Redirect binding

The message is compressed with DEFLATE, base64-encoded, URL-encoded, and placed in a query parameter named `SAMLRequest` or `SAMLResponse`. A `RelayState` parameter carries application state. A signature, when used, is placed in `Signature` and `SigAlg` parameters.

The signature covers a specific string built from the URL-encoded parameter values, not the decoded XML. This is unusual and is a frequent source of bugs. URLs also have length limits, so this binding carries small messages only. See [[21-HTTP-Redirect-Binding]].

### 3.2 HTTP POST binding

The message is base64-encoded and placed in a hidden field of an HTML form. The form is usually submitted automatically by a script. No DEFLATE compression is used. XML signatures inside the message protect it.

The POST binding handles larger messages and keeps them out of the URL. It is the most common binding for delivering a response to the assertion consumer service. See [[22-HTTP-POST-Binding]].

### 3.3 HTTP Artifact binding

Only a small artifact travels through the browser. The artifact is a reference to a message held by the sender. The receiver contacts the sender directly, usually with SOAP, and retrieves the message. This keeps the full assertion out of the browser.

An artifact is base64-encoded. After decoding, it is 44 bytes: a two-byte type code, a 20-byte source identifier, and a 20-byte message handle. The source identifier is derived from a hash of the issuer's entity identifier. See [[23-HTTP-Artifact-Binding]].

### 3.4 SOAP binding

The SAML message is placed in the body of a SOAP 1.1 envelope. SOAP faults report errors. This binding is used for back-channel exchanges such as artifact resolution and queries. TLS normally protects the channel, and message signatures may be added. See [[24-SOAP-Binding]].

### 3.5 Other bindings

The specification also defines PAOS, which reverses the usual HTTP exchange for enhanced clients, and a URI binding. Some older bindings such as HTTP POST SimpleSign are obsolete. Implementations should focus on the four common bindings above.

## 4. The profile layer

A profile combines messages and bindings into a complete workflow. The two most important profiles in this module are the following.

- The Web Browser SSO profile describes how an SP asks an IdP to authenticate a browser user and how the assertion returns to the SP. See [[25-Web-Browser-SSO-Profile]].
- The Single Logout profile describes how sessions at multiple systems are terminated. See [[26-Single-Logout-Profile]].

Other SAML 2.0 profiles cover attribute queries, authentication queries, and assertion IDs. They are used less often in web SSO deployments.

A profile states several things precisely.

1. Which party initiates the exchange.
2. Which messages are sent.
3. Which bindings are allowed for each message.
4. Which elements are required, such as `InResponseTo` or `RelayState`.
5. What the receiver must validate before acting.

## 5. How the layers combine in one login

A typical SP-initiated login uses the layers like this.

```mermaid
sequenceDiagram
    participant B as Browser
    participant SP as Service provider
    participant IdP as Identity provider
    B->>SP: Request protected resource
    SP->>B: AuthnRequest in redirect URL
    B->>IdP: AuthnRequest via HTTP Redirect binding
    IdP->>B: Response in hidden form
    B->>SP: Response via HTTP POST binding
    SP->>SP: Validate assertion
```

The messages come from the protocol layer. The two transport steps use two different bindings. The whole sequence is the Web Browser SSO profile. The browser sees two different encodings but does not interpret either.

Notice that the profile allows different bindings for the request and the response. This is normal. A deployment might use HTTP Redirect for the request and HTTP POST for the response. Another deployment might use POST for both. The metadata declares which bindings each endpoint supports.

## 6. Choosing a binding

The choice of binding affects security and reliability.

| Binding | Carries full message in browser | Signature style | Size limit | Typical use |
|---|---|---|---|---|
| HTTP Redirect | Yes, compressed in URL | Signature over query string | Small, URL length | `AuthnRequest`, `LogoutRequest` |
| HTTP POST | Yes, base64 in form | XML Signature in message | Larger | `Response` to ACS |
| HTTP Artifact | No, only a handle | SOAP exchange and signatures | Small in browser | Sensitive assertions |
| SOAP | No, direct exchange | XML Signature and TLS | Large | Back-channel services |

Guidance for a lab or deployment follows.

1. Use HTTP Redirect for short requests when you need a simple flow.
2. Use HTTP POST for responses with assertions.
3. Consider Artifact when the assertion must not pass through the browser.
4. Use SOAP for back-channel resolution and queries.
5. Always require TLS regardless of binding.

## 7. Protocol fields that profiles depend on

Several protocol fields matter across all bindings. Learning them once avoids repeated confusion.

- `ID` is a unique identifier on each request and response. It is used by `InResponseTo` and by replay caches.
- `InResponseTo` appears in a response and names the request it answers. For an unsolicited response it is absent.
- `Destination` names the endpoint for which the message is intended. The receiver must compare it with the URL that received the message.
- `IssueInstant` records when the message was created.
- `Consent` indicates whether the principal consented to the assertion. The value `urn:oasis:names:tc:SAML:2.0:consent:obtained` means consent was obtained.
- `Status` reports success or failure.
- `RelayState` is not part of the SAML XML at all. It is a binding-level parameter that returns application state to the SP.

> [!important]+ RelayState is opaque
>
> Treat `RelayState` as a value that the SP returns unchanged. Do not put sensitive data in it without protection. Validate it before redirecting a user, because an open redirect can result if the value is used as a URL without checking.

## 8. A small encoding example

The following Python snippet shows the encoding steps of the HTTP Redirect binding without any cryptography. It is illustrative and `NOT_TESTED`.

```python
import base64
import urllib.parse
import zlib

xml = "<samlp:AuthnRequest xmlns:samlp='urn:oasis:names:tc:SAML:2.0:protocol' ID='_demo' Version='2.0' IssueInstant='2026-11-27T10:00:00Z'/>"

compressed = zlib.compress(xml.encode("utf-8"))
encoded = base64.b64encode(compressed).decode("ascii")
query = urllib.parse.urlencode({"SAMLRequest": encoded,
                                "RelayState": "return-to-dashboard"})
print("https://idp.example.test/sso?" + query)
```

Purpose: to demonstrate DEFLATE, base64, and URL encoding in order.

Prerequisites: Python 3.9 or later.

Installation: none.

Execution: `python redirect_encode.py`.

Expected output format: one URL with `SAMLRequest` and `RelayState` query parameters.

Error handling: none needed for the fixed example. In real code, catch `UnicodeEncodeError` and validate URLs.

Security considerations: this snippet does not sign the request. A real deployment must add `SigAlg` and `Signature` and verify them at the receiver. Never place secrets in `RelayState`.

Limitations: the example uses a minimal XML element and does not represent a full `AuthnRequest`.

Testing: `NOT_TESTED`.

## 9. Common confusion resolved

A few short answers help.

- "Is HTTP POST a protocol?" No. It is a binding.
- "Does the profile produce the assertion?" No. The assertion is produced by the IdP using the assertion schema. The profile says when to send it.
- "Is metadata a binding?" No. Metadata describes endpoints and keys. It tells you which bindings a system accepts.
- "Can one message use two bindings?" A message instance uses one binding at a time. Different profile steps may use different bindings.

## 10. Relationship to other notes

[[01-SAML-Fundamentals]] introduces the same blocks at a higher level. [[21-HTTP-Redirect-Binding]] through [[24-SOAP-Binding]] explain each binding. [[25-Web-Browser-SSO-Profile]] and [[26-Single-Logout-Profile]] explain the profiles in full. [[05-Metadata]] shows where bindings are declared.

## 10. Layering in practice

The layered model is not just a teaching device. It predicts where bugs appear. When a login fails, ask which layer failed.

If the XML is rejected by a schema check, the protocol layer is wrong. Perhaps an element is in the wrong namespace or the child order is invalid. If the XML parses but the URL is rejected, the binding layer is wrong. Perhaps DEFLATE was wrapped incorrectly or a parameter is missing. If every message is valid but the sequence is wrong, the profile layer is wrong. Perhaps the SP accepted an unsolicited response when it should not have.

This classification speeds debugging. A developer who mixes the layers may try to fix a schema error by changing the HTTP method, which cannot help. Similarly, a signature failure caused by a wrong verification key is not fixed by changing the binding.

The layers also clarify what a library does. A SAML library usually handles protocol structures and profiles. The HTTP framework handles bindings. Configuration supplies metadata and keys. Knowing the boundary helps you decide whether to look at library code, application code, or configuration.

## 11. How bindings and profiles interact

A profile chooses bindings for each step, but it does not require one binding for the whole flow. This surprises many learners. The Web Browser SSO profile commonly uses HTTP Redirect for the request and HTTP POST for the response. Each message is encoded differently, even though both belong to the same login.

The choice has practical effects. A request in a URL can be bookmarked and replayed. A response in a form body is not stored in browser history. A request signature covers a query string; a response signature is an XML Signature inside the message. A validator must know which signature style applies at which step.

Metadata records the allowed bindings for each endpoint. The sender should pick one that appears in the receiver's descriptor. A sender that uses a binding the receiver did not advertise may still work if the receiver is permissive, but it is outside the agreement and can break after an upgrade.

> [!note]+ Binding selection is negotiated through metadata
>
> There is no runtime negotiation message in SAML. The negotiation is the metadata exchange. If an endpoint lists only HTTP-POST, a sender using HTTP-Artifact is making an unsupported choice.

## 12. Protocol fields that cross layers

Some values appear in more than one layer. Confusing them is common.

`InResponseTo` is a protocol attribute on a response. It links to the request identifier. It is not a binding parameter, even though it travels with the message.

`RelayState` is a binding parameter. It is not part of the SAML XML at all. It may be present in a redirect URL or in a form field. The IdP copies it back without interpretation.

`Destination` is a protocol attribute that names an endpoint. The binding determines which URL actually receives the message. The receiving system compares the two.

`ID` is a protocol attribute used by signatures and by `InResponseTo`. XML Signature references use it to locate the signed element. Duplicate identifiers break both uses.

`SigAlg` and `Signature` in the HTTP Redirect binding are binding-level parameters. They do not appear in the XML. An XML Signature inside the XML is a different thing.

## 13. Common composition mistakes

The following mistakes appear repeatedly in real deployments.

1. Signing the XML inside a redirect message but not signing the query string. The receiver then accepts a URL whose XML was altered in transit.
2. Assuming that a profile defines a binding. It only permits certain bindings; the deployment chooses one.
3. Using a SOAP binding for a browser step. Browsers cannot construct SOAP envelopes.
4. Treating metadata as part of the protocol. Metadata is a separate document exchanged ahead of time.
5. Copying a flow from another deployment without checking which bindings its endpoints advertise.
6. Forgetting that a single login uses two different signature mechanisms.

Each mistake becomes obvious once the layers are kept separate.

## 14. Profiles beyond web SSO

The SAML 2.0 profiles specification also defines other profiles. They are less common but worth knowing.

The assertion query and request profile lets a system request an assertion by identifier. The authentication query profile asks an authority for authentication statements about a subject. The attribute query profile asks for attributes. The authorization decision query profile asks a policy decision point for a decision. These profiles usually use SOAP because they are back-channel exchanges.

The artifact binding profile is not a separate profile in the same sense. It is a binding used by other profiles. Confusing it with a profile leads to the wrong mental model.

For most web deployments, only Web Browser SSO and Single Logout matter. Learn those well first. Add the query profiles when a use case needs them.

## 15. Learning checklist

You should now be able to do the following.

1. State what each of the four layers contributes.
2. Name four SAML bindings and one typical use for each.
3. Explain why a single login can use two different bindings.
4. Distinguish `InResponseTo` from `RelayState`.
5. Distinguish a binding-level signature from an XML Signature.
6. Explain how metadata performs binding negotiation.
7. Describe how layer classification helps debugging.

## 16. Security properties by layer

Each layer contributes a different security property. Keeping them straight helps when writing a threat model.

The assertion layer provides the claims themselves and their confidentiality when encryption is used. The protocol layer provides correlation through identifiers and status reporting. The binding layer provides transport-level integrity for the bytes in transit, either through a query-string signature or through an XML Signature inside the message. The profile layer provides the sequence rules that prevent a message from being accepted in the wrong context.

No single layer is sufficient. A valid XML Signature does not stop a replay. A correct `InResponseTo` does not stop attribute over-release. A TLS connection does not prove that the assertion was intended for your SP. Security comes from the combination.

This is why validation checklists are ordered. Early steps establish authenticity; later steps establish relevance. A failure in an early step makes later steps meaningless, so implementations should stop at the first failure.

## 17. Practical example of layer separation

Consider an SP that redirects a user to an IdP. The application framework constructs the URL. That is the binding layer. A SAML library builds the `AuthnRequest` object. That is the protocol layer. The library fills in a `NameIDPolicy` based on application configuration. That is the assertion-related policy. The login controller decides when to start the flow and where to return the user. That is the profile layer.

When the response arrives, the roles reverse. The framework extracts the form field. The library parses and verifies. The application reads the resulting attributes and creates a session.

A bug at any boundary has a distinct signature. A framework that URL-encodes incorrectly breaks the binding. A library configured with the wrong entity identifier breaks the issuer check. An application that ignores the requested context breaks the profile policy.

## 18. Choosing a profile

Most deployments need only two profiles. Use Web Browser SSO when a user in a browser needs to access an application. Use Single Logout when you need coordinated session termination. Add query profiles only when a back-channel data exchange is required.

Before choosing, ask whether SAML is the right protocol at all. For a browser-only enterprise application with an established IdP, SAML is a good fit. For a mobile application calling an API, OAuth 2.0 with PKCE is usually better. For a single application that only needs login, a simpler protocol may be enough. SAML shines when federation and rich attributes matter.

## 19. Summary

SAML is a layered standard. The assertion carries facts. The protocol defines messages. Bindings carry messages over transports. Profiles define sequences. Metadata supplies endpoints and keys.

Confusion between layers causes many implementation errors. Classify a failure by layer before changing code. Keep signature mechanisms distinct. Remember that a profile permits bindings but does not choose one for you. With this model, the rest of the SAML notes become much easier to follow.

One last clarification helps avoid a common interview mistake. A binding is not a security control by itself. HTTP POST does not make a message safer than HTTP Redirect. The protection comes from signatures, audience checks, time windows, and replay caches. Bindings only decide how bytes move. Choose a binding for size, privacy, and reliability reasons, then apply the same validation regardless of which one you chose.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `RequestAbstractType` | Base type for all requests |
| `StatusResponseType` | Base type for responses |
| `StatusCode` | Success or failure value |
| `AuthnRequest` | Request to authenticate a subject |
| `Response` | Carries status and assertions |
| `Binding` | Transport mapping |
| `Profile` | Message sequence |
| `RelayState` | Binding-level state |
| `Destination` | Intended endpoint |
| `ID` | Identifier used by references |

| Common mistake | Correct approach |
|---|---|
| Signing the XML but not the query string | Sign both when Redirect is used |
| Choosing a binding the receiver did not advertise | Read metadata first |
| Treating Artifact as a profile | It is a binding |
| Copying a flow without checking endpoints | Verify binding support |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What does the protocol layer define?

   Answer: XML message types such as AuthnRequest and Response.

2. What does a binding define?

   Answer: How a message is mapped onto HTTP or SOAP.

3. What does a profile define?

   Answer: The order and rules of a complete use case.

4. What are the four common bindings?

   Answer: HTTP Redirect, HTTP POST, HTTP Artifact, and SOAP.

5. Can one login use two bindings?

   Answer: Yes. Typically Redirect for the request and POST for the response.

6. Is RelayState part of the XML?

   Answer: No. It is a binding parameter.

7. Where does InResponseTo appear?

   Answer: On the response, as a protocol attribute.

8. How is binding negotiation done?

   Answer: Through metadata, not a runtime message.

9. Which signature style does Redirect use?

   Answer: A signature over the encoded query string.

10. Which signature style does POST use?

   Answer: An XML Signature inside the message.

11. What does a schema error indicate?

   Answer: A failure at the protocol layer.

12. What does an unadvertised binding cause?

   Answer: Interoperability failure after an upgrade.

## References

- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Bindings](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML Protocol Schema](https://docs.oasis-open.org/security/saml/v2.0/saml-schema-protocol-2.0.xsd) — OASIS. 12 September 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Metadata](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
