---
title: SAML InResponseTo Validation
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - authnrequest
  - correlation
  - csrf
  - validation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SAML InResponseTo Validation

> [!info]+ Key idea
>
> `InResponseTo` links a SAML response to the authentication request that caused it. The service provider must store each outgoing request ID and accept a response only when its `InResponseTo` value matches a pending request from the same browser session. This prevents unsolicited and injected responses from creating sessions.

## 1. Introduction: why a response needs a parent request

In service-provider-initiated SSO, the application sends an `<samlp:AuthnRequest>` to the identity provider (IdP), the user authenticates, and the IdP returns a `<samlp:Response>`. The response travels back through the browser. Nothing in the transport proves that the response belongs to the request that the SP just sent. An attacker can inject a response into a victim's browser, just as in OAuth login cross-site request forgery.

SAML solves this with an identifier. Every `<samlp:AuthnRequest>` carries an `ID` attribute. The IdP copies that value into the `InResponseTo` attribute of the response and into the `InResponseTo` attribute of `<saml:SubjectConfirmationData>` in the assertion. The SP keeps a record of the request IDs it issued. When a response arrives, the SP checks that `InResponseTo` matches a request it actually sent, in the same browser session, and that the request has not already been used.

> [!warning]+ A valid signature does not create a request relationship
>
> An attacker can obtain a legitimately signed response from an IdP session they control and inject it into a victim's browser. The signature verifies. Only request correlation reveals that the response was not requested by the victim's session. See [[37-SAML-Assertion-Validation-Steps]] for the full sequence.

The lab examples use synthetic request identifiers such as `_req lab-01`. Build the local environment in [[38-Local-IdP-SP-Setup]] before testing.

## 2. Where the identifier appears

A typical flow has three relevant values.

```xml
<samlp:AuthnRequest ID="_req_lab01"
                    Destination="https://idp.lab.example.test/sso"
                    IssueInstant="2026-11-27T10:00:00Z"
                    Version="2.0">
  <saml:Issuer>https://sp.lab.example.test/metadata</saml:Issuer>
</samlp:AuthnRequest>
```

The IdP returns:

```xml
<samlp:Response ID="_resp_lab01"
                InResponseTo="_req_lab01"
                Destination="https://sp.lab.example.test/acs">
  <saml:Assertion ID="_assert_lab01">
    <saml:Subject>
      <saml:NameID>lab-user-01</saml:NameID>
      <saml:SubjectConfirmation Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
        <saml:SubjectConfirmationData InResponseTo="_req_lab01"
                                      Recipient="https://sp.lab.example.test/acs"
                                      NotOnOrAfter="2026-11-27T10:05:00Z" />
      </saml:SubjectConfirmation>
    </saml:Subject>
  </saml:Assertion>
</samlp:Response>
```

Three checks follow from this document:

1. The response `InResponseTo` equals the ID the SP issued.
2. The subject confirmation `InResponseTo` equals the same ID.
3. The pending request entry for that ID is removed so the response cannot be used twice.

A mismatch in either location is a rejection. The subject confirmation check matters because an attacker could in principle construct a response whose outer attribute matches while the inner assertion refers to a different transaction.

## 3. The attack that correlation prevents

The attack mirrors login CSRF in OAuth. The attacker completes a login at the IdP using an account they control. Instead of following the response in their own browser, they induce the victim's browser to post it to the SP's ACS endpoint, for example with a crafted form on a page the victim visits. If the SP accepts any signed response, it creates a session for the attacker's account in the victim's browser. The victim then enters data into what appears to be their own session, but it belongs to the attacker.

With request correlation, the injected response carries an `InResponseTo` for the attacker's transaction. The victim's browser session has no matching pending request. The SP rejects the response and creates no session.

A second scenario is replay of an old response. The `InResponseTo` value refers to a request that the SP already consumed. Even if the assertion is still inside its time window, the pending store has no entry, so the response is rejected. Correlation and the consumed-ID cache work together; see [[29-Assertion-Replay]].

```mermaid
sequenceDiagram
  participant B as Browser
  participant S as SP pending store
  participant I as IdP
  participant A as Attacker

  B->>S: Request login
  S->>S: Save request ID _req_lab01 for this session
  S->>B: Redirect with AuthnRequest
  B->>I: AuthnRequest
  I->>B: Response with InResponseTo _req_lab01
  B->>S: POST response to ACS
  S->>S: Compare and remove pending ID
  A->>B: Inject old response with InResponseTo _req_old
  B->>S: POST injected response
  S->>S: No pending entry found
  S->>B: Reject, no session
```

The diagram shows that the pending store is the deciding factor. A response with no matching entry fails regardless of its signature.

## 4. Implementation rules

A correct implementation follows these rules.

1. Generate the request ID with a cryptographically secure random source, at least 128 bits of entropy. A counter or timestamp is predictable.
2. Store the ID in a server-side pending-request record bound to the browser session before redirecting the user.
3. Include the ID in the AuthnRequest and record the redirect URI and creation time alongside it.
4. On the response, require that `InResponseTo` is present when the SP initiated the flow, that a matching pending record exists, and that the record belongs to the same browser session.
5. Check the subject confirmation `InResponseTo` as well.
6. Remove the pending record on first successful use. A short expiry also removes records that were never answered.
7. Reject responses with no `InResponseTo` unless IdP-initiated SSO is explicitly enabled for that IdP.

> [!important]+ One pending slot is not enough
>
> Users open multiple tabs. Each login attempt must have its own pending ID. Store a collection keyed by request ID, not a single session variable. A single slot makes the first tab's response fail when the second tab overwrites it.

## 5. Implementation with python3-saml

The toolkit exposes the generated request ID through `get_last_request_id()` and the value received in the response through `get_last_response_in_response_to()`. In strict mode the toolkit also validates the correlation itself. The application must still store the outgoing ID before redirecting, because the browser leaves the application at that point.

### 5.1 Before redirect

```python
import secrets
from onelogin.saml2.auth import OneLogin_Saml2_Auth

auth = OneLogin_Saml2_Auth(req)

# The toolkit builds the AuthnRequest. Capture its ID before redirecting.
login_url = auth.login()
request_id = auth.get_last_request_id()

if not request_id:
    raise RuntimeError("No AuthnRequest ID generated")

# Store it in the server-side session with a short expiry.
session.setdefault("saml_pending_requests", {})
session["saml_pending_requests"][request_id] = {
    "created": time.time(),
    "issuer": "https://idp.lab.example.test/metadata",
}
session.modified = True
redirect(login_url)
```

Purpose: record the outgoing request ID so the later response can be correlated. Prerequisites: a configured toolkit, strict mode, and a server-side session store. Explanation: `login()` builds the AuthnRequest URL. `get_last_request_id()` returns the ID placed in that request. The ID is stored in a collection so multiple tabs work. Expected output: the browser is redirected and the session holds one pending entry per tab. Error handling: a missing ID is a configuration or library error and must stop the flow. Security considerations: use a signed or server-side session that the browser cannot rewrite. Limitations: illustrative code, `NOT_TESTED` here. Testing: open two tabs and confirm two pending entries exist.

### 5.2 At the assertion consumer service

```python
auth = OneLogin_Saml2_Auth(req)
auth.process_response()
if auth.get_errors():
    raise ValueError("SAML response rejected")

received_id = auth.get_last_response_in_response_to()
pending = session.get("saml_pending_requests", {})
entry = pending.pop(received_id, None) if received_id else None

if entry is None:
    raise PermissionError("No matching pending AuthnRequest")

session.modified = True
if not auth.is_authenticated():
    raise PermissionError("Not authenticated")

session["name_id"] = auth.get_nameid()
```

Purpose: accept a response only when it answers a request this session issued. Prerequisites: the pending store from 5.1 and strict mode. Explanation: `get_last_response_in_response_to()` returns the `InResponseTo` value from the processed response. `pop` removes the entry, making it single use. A missing entry causes rejection. Expected output: a legitimate first response succeeds; a replay or an injected response raises `PermissionError`. Error handling: clear pending entries older than the allowed window on every login attempt. Security considerations: never fall back to accepting a response when `received_id` is empty. Limitations: this is a pattern, `NOT_TESTED` in this environment. Testing: replay a captured response and confirm the second attempt fails.

### 5.3 Allowing IdP-initiated SSO deliberately

Some deployments allow the IdP to start the flow without an AuthnRequest. In that case `InResponseTo` is absent. This is a conscious policy decision, not an accident. If enabled, the SP must rely on signature, issuer, audience, destination, time, and replay checks, and it should restrict the behaviour to a known IdP. Do not enable it merely to make a failing test pass. An SP that accepts both modes must track which mode a response belongs to, so an unsolicited response cannot satisfy a pending request by accident.

## 6. Logout correlation

The same principle applies to single logout. A `<samlp:LogoutResponse>` carries `InResponseTo` equal to the `ID` of the `<samlp:LogoutRequest>` that started the logout. The SP stores the outgoing logout request ID and checks the response against it. The python3-saml toolkit provides `get_last_request_id()` for logout requests as well. Without this check, an attacker can inject a logout response that makes the SP believe the IdP completed a logout that never happened. See [[09-Single-Logout-Service]] and [[26-Single-Logout-Profile]].

## 7. Security analysis

### 7.1 Assets and trust boundaries

The asset is the binding between a browser session and an authenticated identity. The trust boundary is the browser, which both carries the legitimate response and can be used to inject a forged one. The pending store must live on the server; a value stored only in a browser cookie can be modified or replayed by an attacker who controls the browser.

### 7.2 Threats and mitigations

| Threat | Mechanism | Mitigation |
|---|---|---|
| Login CSRF | Attacker injects their own signed response | Require matching pending request ID |
| Replay of old response | Response refers to consumed request | Remove entry on first use |
| Multiple tabs | Second tab overwrites first pending ID | Store collection keyed by ID |
| Unsolicited injection | Response with no InResponseTo | Reject unless IdP-initiated is allowed |
| Inner/outer mismatch | SubjectConfirmationData refers to other request | Check both locations |
| Pending store poisoning | Attacker fills store with fake IDs | Bind entries to session, expire quickly |

### 7.3 Residual risk

If an attacker can write to the victim's server-side session, correlation provides no protection. Session security is a prerequisite. If IdP-initiated SSO is enabled, the protection is weaker by design and the other checks carry more weight.

## 8. Common mistakes and misconceptions

- Treating `InResponseTo` as optional because some IdPs omit it. It is required for SP-initiated flows.
- Checking only the response attribute and not the subject confirmation attribute.
- Using the assertion ID instead of the request ID for correlation.
- Keeping one global pending value instead of a per-tab collection.
- Accepting any response when `get_errors()` is empty, without comparing the ID.
- Never expiring pending entries, which lets the store grow and extends the replay window.
- Allowing IdP-initiated SSO globally when only one IdP needs it.

## 9. Relation to other validation topics

- [[29-Assertion-Replay]] covers the consumed-ID cache that complements the pending store.
- [[30-Audience-and-Recipient-Validation]] covers who the assertion is for.
- [[28-Signature-Validation-Errors]] covers signature failures.
- [[32-Clock-Skew]] helps choose the pending-entry lifetime.
- [[25-Web-Browser-SSO-Profile]] describes the full browser flow.
- [[26-Single-Logout-Profile]] applies correlation to logout.
- [[42-Assertion-Inspection]] shows how to read these fields from a captured response.

## 10. Summary

`InResponseTo` is the link between an AuthnRequest and its response. Generate a random request ID, store it server-side in the browser session, require an exact match on both the response and the subject confirmation, and remove the entry on first use. Support multiple tabs with a collection, expire unused entries, and reject unsolicited responses unless IdP-initiated SSO is explicitly allowed. Apply the same rule to logout responses. Request correlation is required alongside signature, issuer, audience, destination, and time validation.


## 11. Designing the pending-request store

The pending store is a small state machine. An entry is created when the SP issues an AuthnRequest and is removed when a matching response is consumed or when it expires. Each entry should contain the request ID, the issuer it was sent to, the creation time, the redirect URI used, and any PKCE-like request metadata the deployment needs. The browser holds only a session cookie; the entries live on the server.

Store entries in a collection keyed by request ID. A user who opens three tabs starts three flows, and all three must remain valid. A single session slot fails the first tab when the second tab overwrites it. A collection also supports a user who starts a login, leaves the page, and returns later, as long as the entry has not expired.

Choose an expiry that is short but practical. Five to fifteen minutes covers interactive logins. Remove expired entries on each login attempt and with a background cleanup task, so the store does not grow without bound. A short lifetime also limits the value of a stolen request ID.

The comparison itself is a dictionary lookup on a high-entropy random value, which avoids timing concerns in practice. Still require that the incoming `InResponseTo` is present and non-empty. An attacker who can send a response with no correlation value must not be able to exploit a code path that treats an absent key as a match.

A shared store is required when the SP runs multiple instances. If the AuthnRequest is created on one instance and the response lands on another, a local store would not contain the request ID and the login would fail. Use Redis or a database table with an atomic consume operation. Remove the entry only after validation succeeds, so a rejected response does not destroy a legitimate pending login.

## 12. A worked failure

A lab user opens two tabs and starts a login in each. The SP stores request IDs `_req_a` and `_req_b` in the pending collection. The IdP returns a response for `_req_b` first. The SP finds and removes that entry, creates a session, and continues. The user then completes the first tab, whose response carries `_req_a`. The SP finds that entry and creates a second session, replacing the first in a simple session model.

If the implementation used a single slot, the first tab would have overwritten `_req_a` with `_req_b`. The response for `_req_b` would succeed, but the response for `_req_a` would have no entry and would be rejected. The user would see an inexplicable failure in the first tab. This is a common bug and a useful lab test.

Now consider an injected response. The attacker obtains a signed response for `_req_attacker` from their own IdP session and injects it into the victim's browser. The victim's pending store contains `_req_a` and `_req_b`. There is no entry for `_req_attacker`, so the SP rejects the response. The signature is genuine, but the transaction is not one the victim's session started. This is the precise value of correlation.

A third case is the IdP-initiated response, which carries no `InResponseTo`. If the SP has not explicitly enabled that mode, the response is rejected. If it has, the SP must still check signature, audience, destination, time, and replay. The lab in [[Signed-Assertion-Validation-Lab]] includes these cases so the behaviour can be observed directly.

## 13. Logging and monitoring

Log the request ID, the received `InResponseTo`, and the correlation result for every response. Do not log the full assertion. A mismatch between the two values is a strong signal of an injected or misdirected response. A response with no `InResponseTo` in an SP-initiated flow is equally suspicious.

Track the number of pending entries as a gauge. A sudden increase can indicate an attacker starting many flows to exhaust memory, a common denial-of-service pattern. Apply a per-session limit on pending entries and a global cap. Combine that with rate limiting at the login endpoint.

Retain correlation logs only as long as needed for incident investigation. Request IDs are not secrets, but they can be used to correlate a user's activity across systems, so treat them as identity-linked data. See the audit and monitoring notes in IAM Fundamentals for retention principles.


## 14. Request correlation versus other anti-CSRF mechanisms

Request correlation in SAML plays the same role as the state parameter in OAuth 2.0 and the nonce in OpenID Connect. Each is a random, single-use value created by the relying party and checked on the response. The names differ because the protocols differ, but the property is identical: the response must belong to a transaction the relying party started.

SAML places the value inside the signed protocol message, in `InResponseTo`. OAuth places `state` in a URL parameter outside the signed token. OpenID Connect places `nonce` inside the ID token. In all three cases the value must be stored on the server and bound to the browser session. A client that stores it only in a readable cookie or a hidden form field has no protection against an attacker who can control that value.

The SAML variant has an extra advantage. Because `InResponseTo` appears inside the signed response, an attacker cannot change it without invalidating the signature. The OAuth `state` value is not signed by the authorization server; it is protected by the client's own storage. Neither design is stronger in isolation; both depend on correct client-side state management.

Do not try to reuse one mechanism for another protocol. A SAML `InResponseTo` store is not an OAuth state store, and an OpenID Connect nonce is not a SAML request ID. Keep separate session keys and separate expiry rules. The Login route in an application that supports several protocols may start several transactions at once, and each needs its own identifier.

## 15. Verifying request correlation in the lab

1. Start a login and record the AuthnRequest ID from the SP session and from the decoded redirect. Confirm they are equal.
2. Complete the login and confirm the response carries the same value in both `InResponseTo` locations.
3. Confirm the SP removes the pending entry after success by inspecting the session store.
4. Replay the captured response and confirm rejection because no pending entry remains.
5. Start two logins in two tabs and complete both in reverse order. Confirm both succeed.
6. Inject a response captured from a different IdP session into a fresh browser session. Confirm rejection.
7. Send a response with no `InResponseTo` to an SP that has IdP-initiated SSO disabled. Confirm rejection.

Record the results with identifiers only. The exercise maps directly to the negative tests in [[Signed-Assertion-Validation-Lab]].

## 16. The role of the signed assertion

Because `InResponseTo` sits inside the assertion's subject confirmation, it is covered by the assertion signature. This is why correlation can be checked only after signature verification. If the SP compares an unverified value first, an attacker can set it to a pending ID and pass the correlation step using a forged message.

The verified order is therefore: verify signature and establish that the assertion is genuine, then read `InResponseTo` and compare it with the pending store, then consume the entry. The toolkit's `process_response` performs the cryptographic stage and exposes the correlation value through `get_last_response_in_response_to()`. The application performs the store lookup and removal. Splitting responsibility this way keeps the verification code in the library and the session policy in the application.

A related field is the `ID` of the response itself. It identifies the message, not the transaction. Do not confuse it with `InResponseTo`. The response ID is used in the consumed-ID cache; the request ID is used in the pending store. Keeping the two stores separate makes debugging much easier and prevents an attacker from using a message ID to satisfy a request lookup.


## 17. Summary of correlation rules

Keep the essential rules in one place. Generate a fresh random request ID for every AuthnRequest. Store it server-side, bound to the browser session, with a short expiry. Require an exact match on `InResponseTo` in both the response and the subject confirmation. Remove the entry on first use. Reject a missing value unless IdP-initiated SSO is explicitly enabled. Use a shared store across SP instances. Log the result without logging the assertion. These rules are short, but each one removes a specific attack path; dropping any one reopens that path.

## 18. Comparison with the OAuth state parameter

The OAuth 2.0 state parameter described in the OAuth2 folder solves login cross-site request forgery with the same pattern. A client creates a random value, stores it in the session, sends it in the authorization request, and checks it on the callback. SAML `InResponseTo` differs only in where the value travels: inside a signed XML message rather than a URL parameter. The storage discipline is identical. A team that understands one mechanism already understands the other; the main new detail in SAML is that the value appears twice, on the response and on the subject confirmation, and both must be checked.

A last detail for multi-application environments: include the SP entity ID in each pending entry. An SP that hosts several logical applications under one session domain could otherwise accept a response intended for one application in another application's flow. Store the entity ID alongside the request ID and compare it with the current application before consuming the entry. This is a small addition that closes a cross-application correlation gap.
## References

- [OASIS SAML 2.0 Core](http://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Profiles](http://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Bindings](http://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](http://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [python3-saml toolkit](https://github.com/SAML-Toolkits/python3-saml) — SAML-Toolkits. Accessed 2026-11-27.
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OASIS SAML 2.0 Approved Errata](http://docs.oasis-open.org/security/saml/v2.0/sstc-saml-approved-errata-2.0.html) — OASIS. 1 May 2012. Accessed 2026-11-27.
