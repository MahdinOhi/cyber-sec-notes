---
title: Web Browser SSO Profile
module: Identity and Access Management
category: SAML
difficulty: Advanced
tags:
  - saml
  - sso
  - profile
  - authnrequest
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Profiles
  - OASIS SAML 2.0 Bindings
  - OASIS SAML 2.0 Core
---

# Web Browser SSO Profile

> [!info]+ Key idea
>
> The Web Browser SSO profile defines how a service provider asks an identity provider to authenticate a browser user and how a signed assertion returns to the SP. The browser carries the messages, but all trust decisions happen between the two systems.

This note brings the earlier SAML notes together in one complete flow. It explains the SP-initiated and IdP-initiated variants, the bindings used at each step, and the validation requirements. It is the most important profile in practical SAML deployments.

## 1. Profile purpose

The Web Browser SSO profile answers a specific question. A user visits an application with no local session. How does the application learn who the user is without asking for a password?

The answer is a choreography of two messages. The SP sends an `AuthnRequest`. The IdP responds with a `Response` containing an assertion. The user's browser carries both. The assertion is signed, so the browser cannot forge it.

## 2. Message flow

The following sequence diagram shows the SP-initiated flow with common binding choices. This is the SAML Web Browser SSO message flow referenced throughout this module.

```mermaid
sequenceDiagram
    participant U as User browser
    participant SP as Service provider
    participant IdP as Identity provider
    U->>SP: Request protected resource
    SP->>SP: Create AuthnRequest with unique ID
    SP->>U: Redirect with SAMLRequest and RelayState
    U->>IdP: Deliver AuthnRequest
    IdP->>U: Authentication challenge
    U->>IdP: Credentials and second factor
    IdP->>IdP: Build and sign assertion
    IdP->>U: HTML form with SAMLResponse
    U->>SP: POST response to ACS
    SP->>SP: Validate assertion and create session
    SP->>U: Session cookie and original page
```

Read the diagram in order. Steps that point back to the same participant are internal work. Those internal steps are where security is enforced.

1. The user asks for a protected page.
2. The SP creates an `AuthnRequest` with a new `ID` and stores that identifier.
3. The SP redirects the browser, placing the request in the query string.
4. The browser delivers the request to the IdP's single sign-on endpoint.
5. The IdP challenges the user if there is no IdP session.
6. The user authenticates.
7. The IdP builds an assertion with conditions and signs it.
8. The IdP returns a form that the browser submits to the ACS.
9. The SP validates the assertion.
10. The SP creates a local session and shows the page.

## 3. The AuthnRequest

An `AuthnRequest` asks the IdP to authenticate a user. The schema defines these important attributes.

| Attribute | Meaning |
|---|---|
| `ID` | Unique identifier of the request |
| `Version` | Must be `2.0` |
| `IssueInstant` | Time the request was created |
| `Destination` | The IdP endpoint that receives the request |
| `ForceAuthn` | Ask for fresh authentication even if a session exists |
| `IsPassive` | Ask the IdP to avoid showing a user interface |
| `ProtocolBinding` | Preferred binding for the response |
| `AssertionConsumerServiceIndex` | Index of the ACS that should receive the response |
| `AssertionConsumerServiceURL` | Explicit ACS URL |
| `AttributeConsumingServiceIndex` | Index of desired attributes from metadata |
| `ProviderName` | Human-readable name of the SP |

The request may contain a `NameIDPolicy` and a `RequestedAuthnContext`. These were explained in [[14-NameID]] and [[17-Authentication-Context]].

A signed request proves that the SP created it. The signature style depends on the binding. With HTTP Redirect the signature is over the query string. With HTTP POST it is an XML Signature. See [[21-HTTP-Redirect-Binding]].

## 4. The Response

The IdP returns a `Response` with these important attributes.

| Attribute | Meaning |
|---|---|
| `ID` | Unique identifier of the response |
| `InResponseTo` | The request this response answers |
| `Destination` | The ACS URL for which the response is intended |
| `IssueInstant` | Time the response was created |

It contains an `Issuer`, a `Status`, and one or more assertions or encrypted assertions. The status code must be `Success` for a login to proceed.

The assertion must carry a subject with bearer confirmation, conditions with an audience restriction, an authentication statement, and optionally an attribute statement. The exact structure is in [[12-XML-Assertion-Structure]].

## 5. Binding choices

The profile allows several combinations.

| Step | Common binding | Alternative |
|---|---|---|
| Request from SP to IdP | HTTP Redirect | HTTP POST |
| Response from IdP to SP | HTTP POST | HTTP Artifact |
| Logout messages | HTTP Redirect | SOAP or HTTP POST |

Using Redirect for the request and POST for the response is the most common combination. It keeps the URL short and puts the assertion in a form body. Using Artifact keeps the assertion out of the browser entirely. See [[23-HTTP-Artifact-Binding]].

The diagram below shows the layering of the profile.

```mermaid
flowchart TD
  A["Web Browser SSO Profile"] --> B["AuthnRequest message"]
  A --> C["Response with assertion"]
  B --> D["HTTP Redirect binding"]
  C --> E["HTTP POST binding"]
  D --> F["Browser carries encoded request"]
  E --> G["Browser posts encoded response"]
```

Each arrow means "uses." The profile decides the order; the bindings decide the encoding.

## 6. SP-initiated versus IdP-initiated

### 6.1 SP-initiated

The SP starts the flow when a user requests a protected resource. This is the normal case. The response has an `InResponseTo` value that matches the stored request identifier. The SP checks that linkage.

### 6.2 IdP-initiated

The IdP starts the flow without a prior request. The user clicks an application tile at the IdP. The response has no `InResponseTo` attribute.

IdP-initiated SSO is convenient but weaker. The SP cannot verify that the assertion answers a request it made. If the deployment allows it, the decision must be explicit and the SP must apply all other checks. Many security guides recommend disabling unsolicited responses unless a specific workflow requires them.

> [!warning]+ Unsolicited responses widen the attack surface
>
> Without `InResponseTo`, an attacker has one less value to guess. If you must accept IdP-initiated SSO, require a strong signature, strict audience checks, short time windows, and a replay cache.

## 7. Validation requirements

The SP performs every check in the full validation list before creating a session. The most important are listed here.

1. Verify the signature on the assertion or response with the pinned IdP key.
2. Confirm the issuer matches the expected IdP entity identifier.
3. Confirm the status is `Success`.
4. Confirm `Destination` matches the ACS URL that received the message.
5. Confirm `InResponseTo` matches a stored request, unless unsolicited responses are allowed.
6. Check both time windows with a small skew.
7. Check the audience restriction includes this SP.
8. Confirm bearer confirmation data has the correct recipient.
9. Enforce `OneTimeUse` with a replay cache when present.
10. Map the NameID to a local account using a trusted rule.
11. Record the session index for logout.

The complete checklist is in [[37-SAML-Assertion-Validation-Steps]].

## 8. Session establishment

After validation, the SP creates a local session. It sets a cookie with `Secure`, `HttpOnly`, and `SameSite` attributes where appropriate. The session lifetime should respect `SessionNotOnOrAfter` from the authentication statement when present.

The SP stores the session index so [[26-Single-Logout-Profile]] can find the session later. It also stores the IdP entity identifier so logout messages go to the right place.

## 9. Failure handling

If validation fails, the SP must not create a session. It should show a generic error and log the details internally. Useful log fields include the response identifier, the issuer, the failed step, and the receiving endpoint.

Never include the assertion content in a user-facing error. It may contain personal attributes.

## 10. A minimal AuthnRequest

The following XML shows a synthetic request. It is illustrative and `NOT_TESTED`.

```xml
<samlp:AuthnRequest xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
    xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
    ID="_req-11001" Version="2.0"
    IssueInstant="2026-11-27T23:00:00Z"
    Destination="https://idp.example.test/sso"
    ProtocolBinding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
    AssertionConsumerServiceURL="https://app.example.test/saml/acs">
  <saml:Issuer>https://app.example.test/metadata</saml:Issuer>
  <samlp:NameIDPolicy
      Format="urn:oasis:names:tc:SAML:2.0:nameid-format:persistent"
      AllowCreate="true"/>
  <samlp:RequestedAuthnContext Comparison="exact">
    <saml:AuthnContextClassRef>
      urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport
    </saml:AuthnContextClassRef>
  </samlp:RequestedAuthnContext>
</samlp:AuthnRequest>
```

Notice that `NameIDPolicy` and `RequestedAuthnContext` are in the protocol namespace. The `AuthnContextClassRef` inside them is in the assertion namespace.

## 11. Common mistakes

1. Not storing the request `ID` before redirecting.
2. Using a request `ID` that is not unique.
3. Allowing unsolicited responses without an explicit decision.
4. Accepting a response at any endpoint.
5. Creating a session before validation completes.
6. Ignoring `RelayState` validation and creating an open redirect.
7. Not recording the session index, which breaks logout.

## 12. Relationship to other notes

[[07-SAML-Architecture]] gives the component view. [[08-Assertion-Consumer-Service]] details the receiving endpoint. [[21-HTTP-Redirect-Binding]] and [[22-HTTP-POST-Binding]] explain the encodings. [[26-Single-Logout-Profile]] ends the sessions started here. The `SSO/` module compares this profile with other SSO systems.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `AuthnRequest` | Ask the IdP to authenticate |
| `Response` | Carry status and assertions |
| `InResponseTo` | Link to a request |
| `RelayState` | Opaque application state |
| `ACS` | Receiving endpoint |
| `ForceAuthn` | Require fresh authentication |
| `IsPassive` | Avoid user interface |
| `ProtocolBinding` | Preferred response binding |
| `SP-initiated` | Flow started by the SP |
| `IdP-initiated` | Unsolicited response |

| Common mistake | Correct approach |
|---|---|
| Not storing the request ID | Store before redirecting |
| Allowing unsolicited responses silently | Make an explicit decision |
| Creating a session before validation | Validate first |
| Ignoring RelayState validation | Prevent open redirects |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What is the purpose of the profile?

   Answer: Let a browser user sign in once and access an application.

2. Which two messages are central?

   Answer: AuthnRequest and Response.

3. Which bindings are common?

   Answer: Redirect for the request, POST for the response.

4. What does InResponseTo do?

   Answer: Binds the response to a stored request.

5. What is an unsolicited response?

   Answer: One without a prior request.

6. Why is it weaker?

   Answer: The SP cannot verify request linkage.

7. What does ForceAuthn ask for?

   Answer: Fresh authentication.

8. What does ProtocolBinding indicate?

   Answer: The preferred binding for the response.

9. When is a session created?

   Answer: After full validation.

10. What should the session store?

   Answer: Local account, IdP, and session index.

11. Why record the session index?

   Answer: For single logout.

12. What does RelayState carry?

   Answer: The original destination or an opaque token.

## Deep review of the Web Browser SSO profile

This profile is the core practical use of SAML. It defines a complete login choreography.

The SP starts when a user requests a protected resource. It creates an `AuthnRequest` with a unique identifier and stores that identifier. It may also store the original destination. The request goes to the IdP through the browser, usually with the HTTP Redirect binding.

The IdP identifies the SP from the issuer. It reads `ForceAuthn`, `IsPassive`, `NameIDPolicy`, and `RequestedAuthnContext`. It reuses an existing session when allowed, or authenticates the user. It then builds an assertion with a subject, conditions, an authentication statement, and optional attributes. It signs the assertion and wraps it in a response.

The response returns through the browser, usually with HTTP POST. The SP validates the signature, issuer, status, destination, request linkage, audience, times, recipient, and replay state. Only then does it create a session.

`InResponseTo` binds the response to the stored request. An unsolicited response has no such value. Accepting one is a policy decision that weakens request linkage.

`RelayState` carries application state. It is binding-level, not XML. It must be validated before use as a redirect target.

The SP stores the session index so logout can find the session. It sets a session cookie with appropriate attributes. The session lifetime should respect `SessionNotOnOrAfter` when present.

Study questions:

1. What starts the flow? Answer: a request for a protected resource.
2. What does the SP store before redirecting? Answer: the request identifier.
3. Which bindings are common? Answer: Redirect for the request, POST for the response.
4. What does InResponseTo verify? Answer: that the response answers a stored request.
5. What is an unsolicited response? Answer: one without a prior request.
6. What does ForceAuthn request? Answer: fresh authentication.
7. When is the session created? Answer: after full validation.
8. What is RelayState? Answer: opaque state returned to the SP.
9. Why record the session index? Answer: for single logout.
10. What caps the local session? Answer: SessionNotOnOrAfter when present.


## Advanced design considerations

The Web Browser SSO profile is where all SAML building blocks meet. A successful login depends on correct behaviour in both systems and in the browser between them. The browser is a courier. It can be replaced by a script, so every security decision must be made at the SP.

Request state is the first requirement. The SP must store the request identifier before redirecting the user. That store must be shared across servers. It should also hold the original destination and a creation time so old responses can be rejected.

The IdP decides how to authenticate. It honours `ForceAuthn` and `IsPassive` where possible, reads the requested identifier format and context, and applies its release policy. It then creates an assertion with a short window and an audience restriction naming the SP. It signs the assertion and wraps it in a response.

The response returns through the browser, usually by POST. The SP must verify the signature using a pinned key, then check issuer, status, destination, request linkage, audience, times, recipient, and replay state. Only after all checks does it create a session.

Unsolicited responses are the main policy decision. An IdP-initiated flow is convenient when users click an application tile. But without `InResponseTo`, the SP cannot bind the response to a request it made. If the deployment allows it, all other checks must be strict and the code path should be explicit.

`RelayState` returns the user to the original page. It is opaque binding-level state. An SP should map it to a stored value or validate it against an allowlist. Treating it as a trusted URL creates an open redirect.

Session creation records the local account, the IdP, and the session index. The session index enables logout. The session lifetime should respect `SessionNotOnOrAfter` when present.

## Further case study: the two-server login

An SP runs two application servers behind a load balancer. Pending request identifiers are stored in each server's memory. A user starts a login on server one. The IdP returns the response, and the load balancer sends it to server two. Server two has no record of the request identifier and rejects the response.

The user retries. Sometimes the retry lands on server one and succeeds. The symptom appears random and is reported as an IdP problem. The root cause is local state.

The fix is a shared store for pending requests, replay entries, and session index mappings. A short time-to-live keeps the store small. The same store supports logout.

A second case involves `RelayState`. The SP places a full URL in it. An attacker modifies the returned value to an external site. The SP redirects without validation, and the user lands on a phishing page after a genuine login. Use an opaque token.

A third case creates the session before checking the audience. A response intended for another application is accepted. Validation must finish first.

## Further operational checklist

1. Store request identifiers before redirecting.
2. Share all SAML state across servers.
3. Use an explicit policy for unsolicited responses.
4. Verify the signature with a pinned key.
5. Check issuer, status, destination, and request linkage.
6. Check audience, times, recipient, and replay state.
7. Validate RelayState before redirecting.
8. Map NameID to a local account with a trusted rule.
9. Record the session index.
10. Cap session lifetime with SessionNotOnOrAfter.

## Further worked example

The following Python snippet sketches the pending request record. It is teaching code and is `NOT_TESTED`.

```python
from dataclasses import dataclass
from datetime import datetime, timezone

@dataclass
class PendingRequest:
    request_id: str
    destination: str
    created: datetime

def new_request(request_id, destination):
    return PendingRequest(request_id, destination,
                          datetime.now(timezone.utc))
```

Purpose: to show the state that must survive the browser round trip. Prerequisites: Python 3.9. Installation: none. Execution: create a record before redirecting. Expected output: a PendingRequest object. Error handling: none needed. Security considerations: store this in a shared, expiring cache. Limitations: no serialization or cleanup is shown. Testing: `NOT_TESTED`.

## Further integration notes

The flow uses [[21-HTTP-Redirect-Binding]] and [[22-HTTP-POST-Binding]]. The receiving endpoint is [[08-Assertion-Consumer-Service]]. Bindings are selected from [[05-Metadata]]. Logout is in [[26-Single-Logout-Profile]]. The full validation sequence is in [[37-SAML-Assertion-Validation-Steps]]. The SSO module compares this profile with other systems.

## Further study questions

1. What starts the flow? Answer: A request for a protected resource.
2. What does the SP store before redirecting? Answer: The request identifier.
3. Which bindings are common? Answer: Redirect for the request, POST for the response.
4. What does InResponseTo verify? Answer: That the response answers a stored request.
5. What is an unsolicited response? Answer: One without a prior request.
6. What does ForceAuthn request? Answer: Fresh authentication.
7. When is the session created? Answer: After full validation.
8. What is RelayState? Answer: Opaque state returned to the SP.
9. Why record the session index? Answer: For single logout.
10. What caps the local session? Answer: SessionNotOnOrAfter when present.
11. Why share state? Answer: Responses may reach another server.
12. Why validate RelayState? Answer: To prevent open redirects.

## Final review: Web Browser SSO profile

This final section consolidates the operational view of Web Browser SSO profile. It is written for a reader who has finished the earlier sections and wants a compact checklist before applying the material in a lab.

### Threat summary

The main risks in this area are forged or altered messages, replay of captured messages, misrouting to the wrong endpoint, and leakage of sensitive values. Each risk has a matching control. Signatures and pinned keys address forgery. Time windows, request linkage, and replay caches address replay. Exact comparison of endpoint and audience values addresses misrouting. Encryption and careful logging address leakage. A deployment is secure only when all four families of control are present, because a gap in one family is not compensated by strength in another.

### Implementation summary

Use a maintained library for protocol handling. Keep configuration in metadata and keep stable rules in code. Centralize validation so every endpoint applies the same checks. Store all cross-request state in a shared expiring store. Load keys and endpoints at startup and refresh them on a schedule with a staging file and an atomic swap. Emit metrics for successes and for each validation failure reason. These habits make failures visible and reduce the chance that a change introduces a silent gap.

### Verification summary

Test the happy path, then test each rejection condition. A negative test should assert that no session was created, not merely that the request returned. Include cases with malformed XML, wrong keys, wrong issuers, wrong audiences, expired times, missing request linkage, and replayed identifiers. Keep synthetic identities and isolated systems for all testing. Never use production accounts or credentials in a lab.

### Final review questions

1. What starts the flow? Answer: Protected resource request.
2. Store before redirect? Answer: Request identifier.
3. Common bindings? Answer: Redirect, then POST.
4. InResponseTo verifies? Answer: Response matches stored request.
5. Unsolicited response? Answer: No prior request.
6. ForceAuthn? Answer: Fresh authentication.
7. When session created? Answer: After full validation.
8. RelayState? Answer: Opaque state.
9. Record session index? Answer: For logout.
10. Caps local session? Answer: SessionNotOnOrAfter.
11. Share state? Answer: Yes.
12. Validate RelayState? Answer: Yes.

## SSO profile trade-offs

The profile is a choreography across an untrusted courier. The SP must remember a request identifier before sending the user away. The IdP must authenticate before issuing anything. The SP must validate before creating a session. Each step depends on the previous one.

SP-initiated and IdP-initiated flows differ in linkage. The first has InResponseTo. The second does not. A deployment that allows unsolicited responses accepts weaker proof and must compensate with strict checks elsewhere.

The bindings are chosen per step. Redirect suits short requests. POST suits responses with assertions. Artifact keeps the assertion out of the browser. Metadata declares which bindings each endpoint supports.

Session creation is the last step and must come after validation. Record the local account, the IdP, and the session index. Use RelayState only as opaque state.

### Additional review questions

1. What starts the flow? Answer: Protected resource request.
2. What does SP store? Answer: Request identifier.
3. Where must it be stored? Answer: In a shared store.
4. Which bindings are common? Answer: Redirect then POST.
5. What does IdP do first? Answer: Identify SP from issuer.
6. What does ForceAuthn do? Answer: Require fresh authentication.
7. What does IsPassive do? Answer: Avoid user interface.
8. What does NameIDPolicy request? Answer: A format.
9. What does RequestedAuthnContext request? Answer: A method class.
10. What is InResponseTo? Answer: Link to a stored request.
11. What is RelayState? Answer: Opaque state.
12. Why validate RelayState? Answer: Open redirect.
13. When session created? Answer: After validation.
14. What is recorded? Answer: Account, IdP, session index.
15. What caps session? Answer: SessionNotOnOrAfter.
16. Why record session index? Answer: For logout.
17. Are unsolicited responses weaker? Answer: Yes.
18. Why short assertion window? Answer: Limit replay.
19. Can both bindings appear? Answer: Yes.
20. Why centralize validation? Answer: Consistency.

## References

- [OASIS SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Bindings](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML Protocol Schema](https://docs.oasis-open.org/security/saml/v2.0/saml-schema-protocol-2.0.xsd) — OASIS. 12 September 2005. Accessed 2026-11-27.
