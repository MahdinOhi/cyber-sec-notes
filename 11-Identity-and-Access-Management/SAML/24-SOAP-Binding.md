---
title: SOAP Binding
module: Identity and Access Management
category: SAML
difficulty: Advanced
tags:
  - saml
  - bindings
  - soap
  - back-channel
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Bindings
  - W3C SOAP 1.1
---

# SOAP Binding

> [!info]+ Key idea
>
> The SOAP binding carries SAML messages inside a SOAP envelope over a direct connection. It is used for back-channel exchanges such as artifact resolution, queries, and identifier management, not for ordinary browser redirects.

SOAP is a messaging framework that defines an XML envelope. SAML 2.0 maps its protocol messages into SOAP so two systems can talk directly without a browser in the middle. This note explains the envelope, the error model, and the security requirements. See [[23-HTTP-Artifact-Binding]] for a common use.

## 1. When SOAP is used

The SOAP binding appears in the following situations.

- Resolving an artifact into the real SAML message.
- Querying an attribute authority with `AttributeQuery`.
- Querying authentication statements with `AuthnQuery`.
- Managing identifiers with `ManageNameIDRequest`.
- Sending logout messages over a back channel.

These exchanges are system-to-system. The user's browser is not carrying the message. That makes SOAP useful when the browser cannot be trusted with content or when a direct response is needed.

## 2. SOAP 1.1 envelope

SAML 2.0 uses SOAP 1.1. A SOAP message has an `Envelope` with an optional `Header` and a required `Body`. The SAML protocol message is placed in the body.

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
               xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
               xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion">
  <soap:Header/>
  <soap:Body>
    <samlp:ArtifactResolve ID="_resolve-2001" Version="2.0"
        IssueInstant="2026-11-27T22:00:00Z"
        Destination="https://idp.example.test/artifact-resolution">
      <saml:Issuer>https://app.example.test/metadata</saml:Issuer>
      <samlp:Artifact>SYNTHETIC_ARTIFACT</samlp:Artifact>
    </samlp:ArtifactResolve>
  </soap:Body>
</soap:Envelope>
```

This example is illustrative and `NOT_TESTED`. A real message includes a signature on the SAML element, and often WS-Security elements in the header.

## 3. Request and response

A SOAP request carries one SAML request in the body. The responder places the corresponding SAML response in the body of a SOAP response.

For artifact resolution, the request is `ArtifactResolve` and the response is `ArtifactResponse`. The `ArtifactResponse` contains the original protocol message, such as a `Response` with assertions.

The SAML status inside the response is authoritative. The SP must check it even when the HTTP status and SOAP processing succeeded.

## 4. Error handling

SOAP defines faults for transport-level errors. SAML also defines its own status codes inside SAML responses. These are different layers.

| Layer | Error mechanism | Example |
|---|---|---|
| HTTP | Status code | 500 for server failure |
| SOAP | `soap:Fault` in the body | Invalid envelope or processing error |
| SAML | `Status` / `StatusCode` | `Requester`, `Responder`, `VersionMismatch` |

A successful HTTP and SOAP exchange may still contain a SAML failure status. The SP must inspect the SAML status before treating the exchange as successful.

## 5. Transport security

SOAP messages normally travel over HTTPS. Server authentication is required. Mutual TLS gives stronger assurance because both sides present certificates.

TLS protects the connection but not the message after it is stored or forwarded. SAML signatures on the messages should still be used. In particular, an `ArtifactResponse` should be signed so the receiver can prove who created it. See [[19-XML-Signature]].

> [!warning]+ TLS alone is not message authentication
>
> A TLS connection proves that you are talking to a host with a valid certificate. It does not prove that the SAML message was created by the expected entity if intermediaries can modify it. Keep message-level signatures.

## 6. WS-Security

SOAP supports WS-Security headers for signatures, encryption, and tokens. SAML itself defines message-level signatures inside the SAML XML. Implementations must agree on which mechanism they use. Mixing two signature layers without a clear rule creates confusion about which one protects the consumed content.

For learning, keep the model simple. Verify the SAML signature on the SAML element, and require TLS with a trusted server certificate.

## 7. Validation steps

A SOAP responder validates the following.

1. The SOAP envelope is well formed and uses SOAP 1.1.
2. The SAML message in the body has a valid signature.
3. The issuer matches the expected entity from metadata.
4. The destination matches the endpoint that received the message.
5. The request identifier and `InResponseTo` linkage are correct.
6. The status and any returned assertion pass normal checks.

A SOAP requester validates the response in the same way. See [[37-SAML-Assertion-Validation-Steps]].

## 8. Inspecting a SOAP body in Python

The following snippet extracts the SAML element from a SOAP envelope. It is illustrative and `NOT_TESTED`.

```python
from xml.etree import ElementTree as ET

SOAP = "{http://schemas.xmlsoap.org/soap/envelope/}"
root = ET.parse("soap-request.xml").getroot()
body = root.find(f"{SOAP}Body")

if body is None or len(body) == 0:
    raise SystemExit("empty SOAP body")

message = body[0]
print("Local name:", message.tag.split("}")[-1])
print("ID:", message.get("ID"))
print("Destination:", message.get("Destination"))
```

Purpose: to show how a SAML message is located inside a SOAP envelope.

Prerequisites: Python 3.9 or later and a SOAP XML file.

Installation: none.

Execution: `python inspect_soap.py`.

Expected output format: three labelled lines.

Error handling: malformed XML raises `ParseError`. An empty body exits with an error message.

Security considerations: the snippet does not validate the signature or the SOAP fault. A production implementation must check both.

Limitations: WS-Security headers are ignored.

Testing: `NOT_TESTED`.

## 9. Advantages and limitations

Advantages include direct responses, no browser size limit, and the possibility of mutual authentication. Limitations include the need for network reachability, more complex configuration, and additional XML layers that increase parsing risk.

## 10. Common mistakes

1. Using SOAP 1.2 namespaces when SAML expects SOAP 1.1.
2. Ignoring the SAML status because HTTP returned 200.
3. Relying on TLS without message signatures.
4. Accepting a SOAP fault as a SAML response.
5. Placing the SAML message in the header instead of the body.

## 11. Relationship to other notes

[[23-HTTP-Artifact-Binding]] uses SOAP for resolution. [[06-Binding-Protocol-Profile]] explains bindings generally. [[19-XML-Signature]] covers message signatures. [[05-Metadata]] declares SOAP endpoints.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `SOAP Envelope` | Outer XML container |
| `SOAP Header` | Optional header area |
| `SOAP Body` | Carries the SAML message |
| `SOAP Fault` | Error structure |
| `ArtifactResolve` | Common SOAP payload |
| `SAML Status` | Protocol-level result |
| `TLS` | Transport protection |
| `WS-Security` | Header-based security |
| `SOAP 1.1` | Version used by SAML |
| `Back channel` | Direct exchange |

| Common mistake | Correct approach |
|---|---|
| Using SOAP 1.2 namespaces | Use SOAP 1.1 |
| Ignoring SAML status | Check it after SOAP processing |
| Relying on TLS alone | Keep message signatures |
| Putting SAML in the header | Place it in the body |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What does the SOAP binding carry?

   Answer: SAML messages in a SOAP envelope.

2. Which SOAP version does SAML 2.0 use?

   Answer: SOAP 1.1.

3. Where does the SAML message go?

   Answer: In the SOAP body.

4. Name a common use.

   Answer: Artifact resolution.

5. What does a SOAP Fault report?

   Answer: Envelope or processing errors.

6. Does HTTP 200 mean SAML success?

   Answer: No. Check the SAML Status.

7. What does TLS provide?

   Answer: Connection protection.

8. Why keep message signatures?

   Answer: TLS does not protect stored or forwarded messages.

9. What is WS-Security?

   Answer: A framework for security headers.

10. Can logout use SOAP?

   Answer: Yes, as a back-channel binding.

11. What is a validation risk?

   Answer: Confusion between two signature layers.

12. What limits SOAP use?

   Answer: It needs direct connectivity.

## Deep review of the SOAP binding

SOAP is a messaging framework with an envelope, an optional header, and a body. SAML 2.0 places its protocol messages in the SOAP body and uses SOAP 1.1.

SOAP appears in back-channel exchanges. The most common is artifact resolution. It also appears in attribute queries, authentication queries, and identifier management. These exchanges do not involve a browser, so direct system-to-system transport is appropriate.

Three error layers exist. HTTP reports transport status. SOAP reports envelope and processing errors through `soap:Fault`. SAML reports protocol results through `Status` and `StatusCode`. A successful HTTP response and a successful SOAP exchange can still contain a SAML failure status. The SP must inspect it.

TLS protects the connection. Message signatures protect the message after it is stored or forwarded. Relying on TLS alone leaves a gap. SAML defines signatures on the SAML element itself, so keep them.

WS-Security adds another signature layer in the SOAP header. Some deployments use it. Mixing two layers without a clear rule creates confusion about which signature protects the data being consumed. Keep the model simple.

A common implementation error is using the SOAP 1.2 namespace. SAML 2.0 expects SOAP 1.1. Another is placing the SAML message in the header instead of the body. Schema validation catches both.

Study questions:

1. Which SOAP version does SAML use? Answer: SOAP 1.1.
2. Where does the SAML message go? Answer: in the SOAP body.
3. Name a common use. Answer: artifact resolution.
4. What reports SOAP errors? Answer: soap:Fault.
5. What reports SAML errors? Answer: Status and StatusCode.
6. Does HTTP 200 mean success? Answer: no.
7. Why keep message signatures with TLS? Answer: TLS does not protect stored messages.
8. What is WS-Security? Answer: a framework for security in SOAP headers.
9. What happens with the wrong namespace? Answer: schema validation fails.
10. What limits SOAP use? Answer: it requires direct connectivity.


## Advanced design considerations

SOAP provides a structured envelope for back-channel SAML messages. SAML 2.0 uses SOAP 1.1 and places the protocol message in the SOAP body. The header is available for WS-Security elements, but many deployments keep the model simpler and sign the SAML element itself.

Three error layers must be distinguished. HTTP status codes describe transport outcomes. SOAP faults describe envelope or processing errors. SAML status codes describe protocol outcomes. A request can receive HTTP 200, a well-formed SOAP response, and a SAML failure status. Only the SAML status tells the application whether the operation succeeded.

Transport security is mandatory for SOAP exchanges. Server certificate validation protects against impersonation. Mutual TLS adds client authentication and is useful when the responder needs strong proof of the caller. Even with TLS, message signatures are valuable because messages may be stored or forwarded.

WS-Security adds complexity. It can carry signatures and tokens in the SOAP header. Some federation products use it. A deployment that uses both WS-Security signatures and SAML signatures must define which one protects the consumed content. Ambiguity creates the same class of problem seen in XML signature wrapping.

Implementation errors are common. Using SOAP 1.2 namespaces causes schema validation failures. Placing the SAML message in the header instead of the body violates the SAML binding. Ignoring the SAML status treats failures as success. Parsing SOAP with an unsafe XML parser creates denial-of-service risk.

SOAP is less common than browser bindings because it requires direct connectivity. That is also its strength. Back-channel logout does not depend on the browser completing a sequence.

## Further case study: the successful failure

An SP sends an `ArtifactResolve` over SOAP. The HTTP response is 200 and the SOAP envelope is well formed. The SAML status inside the `ArtifactResponse` is `Requester`, meaning the source rejected the request. The SP reads only the HTTP status and treats the exchange as successful. It then tries to parse a message that is not there.

The fix is to inspect the SAML status after SOAP processing. This pattern appears in many integrations. Developers assume that transport success means operation success.

A second case uses a SOAP 1.2 namespace because a library defaults to the newer version. The responder rejects the envelope. The fix is to configure the library for SOAP 1.1.

A third case places the SAML message in the SOAP header for convenience. The responder looks in the body and finds nothing. Schema-aware parsing catches the error during development.

## Further operational checklist

1. Use SOAP 1.1 namespaces.
2. Place the SAML message in the body.
3. Require TLS with server validation.
4. Consider mutual TLS for stronger caller authentication.
5. Keep message signatures.
6. Inspect the SAML status after SOAP processing.
7. Handle SOAP faults separately from SAML failures.
8. Parse with safe XML settings.
9. Bound message size and nesting depth.
10. Define which signature layer is authoritative.

## Further worked example

The following Python snippet extracts a SAML message from a SOAP body. It is teaching code and is `NOT_TESTED`.

```python
from xml.etree import ElementTree as ET

SOAP = "{http://schemas.xmlsoap.org/soap/envelope/}"
root = ET.parse("soap.xml").getroot()
body = root.find(f"{SOAP}Body")

if body is None or len(body) == 0:
    raise SystemExit("empty SOAP body")

message = body[0]
print("Message:", message.tag.split("}")[-1])
print("ID:", message.get("ID"))
```

Purpose: to locate the SAML payload correctly. Prerequisites: Python 3.9 and a SOAP file. Installation: none. Execution: `python read_soap.py`. Expected output: the local name and identifier. Error handling: an empty body exits with a message. Security considerations: the snippet does not validate signatures or status. Limitations: WS-Security headers are ignored. Testing: `NOT_TESTED`.

## Further integration notes

SOAP carries resolution in [[23-HTTP-Artifact-Binding]] and supports queries described in [[06-Binding-Protocol-Profile]]. Message signatures are in [[19-XML-Signature]]. Back-channel logout is covered in [[26-Single-Logout-Profile]] and metadata endpoints in [[05-Metadata]].

## Further study questions

1. Which SOAP version does SAML use? Answer: SOAP 1.1.
2. Where does the message go? Answer: In the SOAP body.
3. Name a common use. Answer: Artifact resolution.
4. What reports SOAP errors? Answer: soap:Fault.
5. What reports SAML errors? Answer: Status and StatusCode.
6. Does HTTP 200 mean success? Answer: No.
7. Why keep message signatures with TLS? Answer: TLS does not protect stored messages.
8. What is WS-Security? Answer: A framework for security in SOAP headers.
9. What happens with the wrong namespace? Answer: Schema validation fails.
10. What limits SOAP use? Answer: It requires direct connectivity.
11. Why bound message size? Answer: To prevent resource exhaustion.
12. Which signature layer is authoritative? Answer: Define it in the deployment; do not guess.

## Final review: SOAP binding

This final section consolidates the operational view of SOAP binding. It is written for a reader who has finished the earlier sections and wants a compact checklist before applying the material in a lab.

### Threat summary

The main risks in this area are forged or altered messages, replay of captured messages, misrouting to the wrong endpoint, and leakage of sensitive values. Each risk has a matching control. Signatures and pinned keys address forgery. Time windows, request linkage, and replay caches address replay. Exact comparison of endpoint and audience values addresses misrouting. Encryption and careful logging address leakage. A deployment is secure only when all four families of control are present, because a gap in one family is not compensated by strength in another.

### Implementation summary

Use a maintained library for protocol handling. Keep configuration in metadata and keep stable rules in code. Centralize validation so every endpoint applies the same checks. Store all cross-request state in a shared expiring store. Load keys and endpoints at startup and refresh them on a schedule with a staging file and an atomic swap. Emit metrics for successes and for each validation failure reason. These habits make failures visible and reduce the chance that a change introduces a silent gap.

### Verification summary

Test the happy path, then test each rejection condition. A negative test should assert that no session was created, not merely that the request returned. Include cases with malformed XML, wrong keys, wrong issuers, wrong audiences, expired times, missing request linkage, and replayed identifiers. Keep synthetic identities and isolated systems for all testing. Never use production accounts or credentials in a lab.

### Final review questions

1. SOAP version? Answer: SOAP 1.1.
2. Where does message go? Answer: SOAP body.
3. Common use? Answer: Artifact resolution.
4. SOAP errors? Answer: soap:Fault.
5. SAML errors? Answer: Status and StatusCode.
6. Does HTTP 200 mean success? Answer: No.
7. Keep message signatures with TLS? Answer: Yes.
8. What is WS-Security? Answer: Security in SOAP headers.
9. Wrong namespace? Answer: Schema validation fails.
10. Limitation? Answer: Requires direct connectivity.
11. Bound message size? Answer: Yes.
12. Which signature layer authoritative? Answer: Define it explicitly.

## SOAP binding trade-offs

SOAP gives SAML a structured back-channel transport. It works where no browser is involved, such as artifact resolution and queries. It needs direct network reachability and careful TLS configuration.

Three error layers must be read in order: HTTP, SOAP, and SAML. A success at the transport layer does not mean the protocol operation succeeded. The SAML status is authoritative.

WS-Security can add another signature layer. A deployment that uses it must define which signature protects the content. Ambiguity creates the same problems seen in wrapping attacks.

Parsing safety still applies. Bound message size and nesting depth. Use a safe XML parser and validate the envelope version.

### Additional review questions

1. Which SOAP version? Answer: SOAP 1.1.
2. Where does message go? Answer: SOAP body.
3. What is the envelope? Answer: Outer container.
4. What is the header for? Answer: Optional metadata.
5. Common use? Answer: Artifact resolution.
6. SOAP error? Answer: soap:Fault.
7. SAML error? Answer: Status and StatusCode.
8. HTTP 200 means success? Answer: No.
9. TLS protects? Answer: The connection.
10. Message signatures protect? Answer: The message itself.
11. What is WS-Security? Answer: Security headers.
12. Use SOAP 1.2? Answer: No.
13. Message in header? Answer: No.
14. Why bound size? Answer: Resource limits.
15. Why safe parser? Answer: Parser attacks.
16. Back-channel logout? Answer: Yes.
17. Queries? Answer: Yes.
18. Limitation? Answer: Direct reachability.
19. Which signature authoritative? Answer: Define explicitly.
20. Why check status? Answer: Operation outcome.

## Key takeaways

1. SOAP carries SAML messages in a SOAP 1.1 envelope, with the protocol message in the body.
2. It is used for back-channel exchanges such as artifact resolution and queries.
3. HTTP status, SOAP faults, and SAML status are three distinct error layers.
4. A successful HTTP and SOAP exchange can still contain a SAML failure status.
5. TLS protects the connection. Message signatures protect the message after it is stored or forwarded.
6. WS-Security adds another signature layer in the SOAP header. Define which layer is authoritative.
7. Using SOAP 1.2 namespaces causes schema validation failures.
8. Placing the SAML message in the header instead of the body violates the binding.
9. Bound message size and nesting depth to prevent resource exhaustion.
10. Parse the envelope with a safe XML parser.
11. Back-channel logout uses SOAP where direct reachability exists.
12. Direct connectivity is both the strength and the limitation of SOAP.

## Final deployment checklist

- Confirm that SOAP 1.1 namespaces are used.
- Confirm that the SAML message is placed in the SOAP body.
- Confirm that the SAML status is inspected after SOAP processing.
- Confirm that SOAP faults are handled separately from protocol failures.
- Confirm that TLS validates the server certificate.
- Confirm that message signatures are verified with metadata keys.
- Confirm that WS-Security layers are explicitly assigned a role.
- Confirm that message size and nesting depth are bounded.
- Confirm that the XML parser is configured safely.
- Confirm that logout endpoints support the chosen bindings.
- Confirm that the envelope schema is validated before parsing the payload.
- Confirm that failures are logged without message contents.

A final note about interoperability. SOAP has a long history and many optional features. Two products that both claim to support the SAML SOAP binding may still disagree about WS-Security headers, character encoding, or fault formatting. Keep the exchange as simple as the specification allows, test the exact combination of products in a lab, and record the working configuration. When an upgrade changes one side, repeat the test rather than assuming compatibility. The goal is a stable, well-understood message path, not the maximum use of optional features. Simplicity is the most reliable security control in back-channel integrations.

A second operational point concerns observability. Record the request identifier, the endpoint, the SOAP outcome, and the SAML status for every exchange. Keep the message body out of the logs unless a controlled debug session requires it. A clear separation between the three layers makes incident review much faster. When a partner changes an endpoint or a certificate, the first signal should come from a metric or an alert rather than from a user who cannot sign in.

Finally, remember that a SOAP exchange has no browser to recover from a failed step. If the responder is unreachable, the requester decides when to give up. Choose a timeout that matches the expected service level, and return a clear error to the user or calling process. A silent hang is worse than an explicit failure because it hides the real problem.

## References

- [OASIS SAML 2.0 Bindings](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [W3C SOAP 1.1](https://www.w3.org/TR/2000/NOTE-SOAP-20000508/) — W3C. Accessed 2026-11-27.
- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Metadata](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
