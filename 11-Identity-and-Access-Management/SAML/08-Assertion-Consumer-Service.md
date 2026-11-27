---
title: Assertion Consumer Service
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - acs
  - service-provider
  - validation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Profiles
  - OASIS SAML 2.0 Bindings
---

# Assertion Consumer Service

> [!info]+ Key idea
>
> The assertion consumer service is the service provider endpoint that receives a SAML response. It decodes the message, validates the assertion against trusted metadata, and only then creates a local application session.

The assertion consumer service (ACS) is the most important endpoint in a service provider. It is the place where a statement from another system becomes a local login. If the ACS is careless, an attacker can forge a login without knowing any password. This note explains what the ACS does, step by step, and how to implement it safely.

## 1. Role of the ACS

The ACS is declared in SP metadata as an `AssertionConsumerService` element with a `Binding`, a `Location`, and an `index`. The `Location` is the exact URL that receives the response. The SP must reject messages delivered to any other URL.

The ACS normally uses the HTTP POST binding. The IdP returns an HTML form to the browser, and the browser posts a base64-encoded `SAMLResponse` to the ACS. The ACS may also support the HTTP Artifact binding, in which case it receives an artifact and resolves it through a back channel. See [[22-HTTP-POST-Binding]] and [[23-HTTP-Artifact-Binding]].

## 2. What the ACS receives

With the HTTP POST binding, the browser sends a form with these fields.

- `SAMLResponse` — base64-encoded XML of the `Response` message.
- `RelayState` — optional state value that the SP supplied in the request.
- Possibly other application fields.

The XML inside `SAMLResponse` contains the issuer, a status, and one or more assertions or encrypted assertions. The following XML shows a minimal successful response that the ACS might receive.

```xml
<samlp:Response xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
                xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
                ID="_resp-2201" Version="2.0"
                IssueInstant="2026-11-27T11:00:00Z"
                Destination="https://app.example.test/saml/acs"
                InResponseTo="_req-8810">
  <saml:Issuer>https://idp.example.test/metadata</saml:Issuer>
  <samlp:Status>
    <samlp:StatusCode Value="urn:oasis:names:tc:SAML:2.0:status:Success"/>
  </samlp:Status>
  <saml:Assertion ID="_assert-2202" Version="2.0"
                  IssueInstant="2026-11-27T11:00:00Z">
    <saml:Issuer>https://idp.example.test/metadata</saml:Issuer>
    <saml:Subject>
      <saml:NameID Format="urn:oasis:names:tc:SAML:2.0:nameid-format:persistent">
        demo-bob-77
      </saml:NameID>
      <saml:SubjectConfirmation Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
        <saml:SubjectConfirmationData NotOnOrAfter="2026-11-27T11:05:00Z"
                                      Recipient="https://app.example.test/saml/acs"
                                      InResponseTo="_req-8810"/>
      </saml:SubjectConfirmation>
    </saml:Subject>
    <saml:Conditions NotBefore="2026-11-27T10:59:30Z"
                     NotOnOrAfter="2026-11-27T11:05:00Z">
      <saml:AudienceRestriction>
        <saml:Audience>https://app.example.test/metadata</saml:Audience>
      </saml:AudienceRestriction>
    </saml:Conditions>
    <saml:AuthnStatement AuthnInstant="2026-11-27T10:59:55Z"
                         SessionIndex="sid-demo-220">
      <saml:AuthnContext>
        <saml:AuthnContextClassRef>
          urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport
        </saml:AuthnContextClassRef>
      </saml:AuthnContext>
    </saml:AuthnStatement>
  </saml:Assertion>
</samlp:Response>
```

This example is illustrative and `NOT_TESTED`. The signature is omitted for readability. Every field shown must be validated.

## 3. The ACS processing sequence

A safe ACS follows a strict order. Each step can reject the message.

```mermaid
flowchart TD
  A["Receive POST to ACS URL"] --> B["Base64 decode XML"]
  B --> C["Check XML structure and schema"]
  C --> D["Verify XML signature with pinned key"]
  D --> E["Check response issuer and status"]
  E --> F["Check Destination and InResponseTo"]
  F --> G["Evaluate Conditions and audience"]
  G --> H["Check SubjectConfirmation bearer data"]
  H --> I["Decrypt if needed and map NameID"]
  I --> J["Record replay state and create session"]
```

The diagram shows ten steps. The order matters. Do not map a NameID or create a session before validation finishes. Do not decrypt attacker-controlled XML with a weak parser configuration.

### 3.1 Decode and parse

The `SAMLResponse` value is base64-encoded. The ACS decodes it and parses the XML with a parser that disables external entity resolution. An unsafe parser can read local files. See [[35-XXE]].

### 3.2 Verify the signature

The ACS verifies the XML Signature on the assertion or on the response. A signature on the response covers the whole response, including nested assertions. A signature on the assertion covers only that assertion. Both patterns are allowed, but the SP must verify the element it consumes.

The verification key comes from the IdP's metadata. The SP must not use a key supplied inside the message. It should also reject weak algorithms such as SHA-1 for signing. See [[19-XML-Signature]] and [[36-Weak-Algorithms]].

### 3.3 Check issuer and status

The issuer of the response and the assertion must match the expected IdP entity identifier. The status code must be `Success`. If the status is a failure code, the ACS shows an error and does not create a session.

### 3.4 Check destination and request linkage

The `Destination` attribute of the response must equal the ACS URL that received the message. The `InResponseTo` value must match a request ID that the SP stored and has not yet consumed. This binds the response to a specific login attempt. See [[31-InResponseTo-Validation]].

### 3.5 Evaluate conditions

The SP checks the time window on `Conditions` and on `SubjectConfirmationData`. It applies a small clock skew to allow for clock differences. It checks the audience restriction and confirms that its own entity identifier is present. It honours `OneTimeUse` with a replay cache and rejects unknown conditions. See [[15-Conditions-and-Audience]] and [[16-NotBefore-and-NotOnOrAfter]].

### 3.6 Check subject confirmation

For bearer confirmation, the subject confirmation data must have a `Recipient` equal to the ACS URL and a `NotOnOrAfter` time that has not passed. If `InResponseTo` is present there too, it must match the same request.

### 3.7 Map the identifier

The SP reads the `NameID` and maps it to a local account. The mapping rule must be deterministic and must not rely on an untrusted display name. If the format is transient, the SP should not treat the value as a permanent account key. See [[14-NameID]].

### 3.8 Create the session

Only after validation succeeds does the SP create a session. It stores the `SessionIndex` for later logout. It sets a session cookie with secure attributes. It redirects the browser to the original destination, using a validated `RelayState`.

## 4. RelayState handling

`RelayState` is a binding-level parameter. The SP places a value in the `AuthnRequest`, and the IdP returns the same value with the response. The SP uses it to restore the user's original destination.

Treat `RelayState` as untrusted on return. An attacker may modify it. Use an opaque token that maps to a stored destination, or validate that a returned URL is a relative path or an allowed host. An unchecked redirect turns the ACS into an open redirect.

## 5. Error handling

The ACS must fail closed. Recommended behaviour follows.

- Reject and log any message that fails a validation step.
- Do not create a partial session.
- Do not reveal detailed validation errors to the browser. Log details internally.
- Return a generic error page.
- Remove the pending request identifier only after a decision is made. A replayed response should fail.

> [!warning]+ Do not fall back to unsigned assertions
>
> Some libraries accept an unsigned assertion if signature validation fails or is misconfigured. Never allow that in production. A deployment should require a signature explicitly.

## 6. A validation snippet in Python

The following snippet demonstrates structural checks using the standard library. It does not verify signatures and must not be used as a complete validator. It is illustrative and `NOT_TESTED`.

```python
from xml.etree import ElementTree as ET
from datetime import datetime, timezone, timedelta
import base64

SAML = "{urn:oasis:names:tc:SAML:2.0:assertion}"
SAMLP = "{urn:oasis:names:tc:SAML:2.0:protocol}"
ACS = "https://app.example.test/saml/acs"
SP_ENTITY = "https://app.example.test/metadata"
SKEW = timedelta(minutes=3)

def parse_time(value):
    return datetime.fromisoformat(value.replace("Z", "+00:00"))

def check(encoded, expected_request_id, now=None):
    xml = base64.b64decode(encoded)
    root = ET.fromstring(xml)
    assertion = root.find(f"{SAML}Assertion")
    if assertion is None:
        return False, "no assertion"

    issuer = (assertion.findtext(f"{SAML}Issuer") or "").strip()
    if issuer != "https://idp.example.test/metadata":
        return False, "issuer"

    conditions = assertion.find(f"{SAML}Conditions")
    if conditions is None:
        return False, "no conditions"
    now = now or datetime.now(timezone.utc)
    if parse_time(conditions.get("NotBefore")) - SKEW > now:
        return False, "too early"
    if parse_time(conditions.get("NotOnOrAfter")) + SKEW <= now:
        return False, "expired"

    audiences = [a.text.strip() for a in conditions.iter(f"{SAML}Audience")]
    if SP_ENTITY not in audiences:
        return False, "audience"

    confirm = assertion.find(f"{SAML}Subject/{SAML}SubjectConfirmation")
    if confirm is None or confirm.get("Method") != \
            "urn:oasis:names:tc:SAML:2.0:cm:bearer":
        return False, "confirmation"
    data = confirm.find(f"{SAML}SubjectConfirmationData")
    if data is None or data.get("Recipient") != ACS:
        return False, "recipient"
    if data.get("InResponseTo") != expected_request_id:
        return False, "in response to"
    return True, "ok"
```

Purpose: to show the order and shape of ACS checks for learning.

Prerequisites: Python 3.9 or later.

Installation: none.

Execution: call `check(encoded_response, stored_request_id)` from a test harness with synthetic data.

Expected output format: a tuple of a boolean and a reason string.

Error handling: malformed XML raises `ParseError`; missing attributes raise `TypeError`. A real implementation must catch both.

Security considerations: this snippet does not verify the XML signature. It does not disable external entities. It does not check replay state or decrypt encrypted assertions. Use a maintained SAML library in production.

Limitations: only one assertion and one bearer confirmation are handled.

Testing: `NOT_TESTED`.

## 7. Operational logging

Useful ACS logs include the following fields.

- Response identifier and assertion identifier.
- Issuer value.
- Validation result and failed step.
- Timestamp and the receiving endpoint.
- Session index after success.

Never log full assertions by default. Assertions may include personal attributes and are sensitive. If full logging is needed for debugging, protect the logs and limit retention.

## 8. Common ACS defects

1. Accepting any certificate that appears in the message.
2. Reading attributes before validation completes.
3. Ignoring `Destination` because the URL "looks right".
4. Using string comparison with trailing whitespace in the issuer.
5. Treating `RelayState` as a trusted URL.
6. Not sharing the pending-request store across servers.
7. Allowing unsigned assertions for compatibility.

Each defect maps to one of the validation steps above.

## 9. Relationship to other notes

[[07-SAML-Architecture]] places the ACS in the SP. [[22-HTTP-POST-Binding]] explains how the form arrives. [[37-SAML-Assertion-Validation-Steps]] gives the complete validation checklist. This note is complemented by [[09-Single-Logout-Service]] for session termination.

## 12. Why the ACS is the highest-risk endpoint

The ACS turns a message from another system into a local login. That makes it the highest-risk endpoint in a service provider. A flaw here lets an attacker become any user without touching the IdP.

Consider what the ACS trusts. It trusts a signature, a set of conditions, an issuer value, and a request linkage. Each of those can be attacked. A signature check that uses a key from the message can be forged. An audience check that uses substring matching can be fooled. A time check with a large skew extends the replay window. A request check that accepts any identifier allows unsolicited responses.

The ACS is also exposed to the internet. It must be reachable by browsers from anywhere. That rules out network isolation as the main control. The protection has to be in the code.

For these reasons, the ACS should be the most reviewed component in the application. Keep it small, keep the validation logic in one place, and add tests for each rejection case. A test suite that only checks successful logins gives no assurance.

## 13. Request linkage in detail

`InResponseTo` binds a response to a request the SP made. The SP stores the request identifier when it sends the user to the IdP. When the response arrives, it looks up that identifier and consumes it.

The lookup and consumption should be atomic. If two responses arrive with the same identifier, only one should be accepted. A race between lookup and deletion can allow both. Use a store operation that removes the entry and reports whether it existed.

The stored record should also contain the destination and the time of creation. A response that arrives too long after the request should be rejected. This limits the window in which an attacker can substitute a response.

IdP-initiated responses have no `InResponseTo`. If the deployment allows them, use a separate code path with explicit configuration. Do not simply skip the check when the attribute is absent, because an attacker may strip it from a response.

## 14. Decoding and parsing safety

The `SAMLResponse` field is untrusted input. Decode it with strict base64 validation. Reject characters outside the expected alphabet instead of silently ignoring them.

Parse the XML with a parser that does not resolve external entities. A malicious document can otherwise cause the parser to read local files or make network requests. Limit the input size and the depth of nesting to prevent resource exhaustion.

After parsing, validate the structure against the expected schema before reading values. A document with two assertions, duplicate identifiers, or unexpected elements should be rejected. Ambiguity at this stage often indicates an attack.

Never use string search to find elements. Use namespace-aware parsing. An attacker can place a look-alike element in a different namespace, and a string search may find the wrong one.

## 15. Session creation after validation

Only a fully validated assertion may create a session. The session should include the following data.

- The local account identifier derived from the NameID.
- The IdP entity identifier that authenticated the user.
- The session index from the authentication statement.
- The authentication time and context class.
- An expiry time that respects `SessionNotOnOrAfter` when present.

The session cookie should use `Secure`, `HttpOnly`, and an appropriate `SameSite` setting. The application should regenerate any session identifier at login to prevent fixation.

The original destination comes from validated state. If `RelayState` is an opaque token, look up the destination in the local store. If it is a URL, check it against an allowlist. Never redirect to an arbitrary value supplied by the browser.

## 16. Observability at the ACS

Good logging makes failures diagnosable without exposing sensitive data.

Log the response identifier, assertion identifier, issuer, and the result of each validation step. Do not log the full assertion by default because it may contain personal attributes. Do not show detailed failure reasons to the browser. A generic error page prevents an attacker from learning which check failed.

Useful metrics include the count of successful logins, the count of failures by reason, and the distribution of issuer values. A new issuer value is a strong signal of a misconfiguration or an attack. A sudden rise in audience failures may mean an IdP changed its entity identifier.

Track the age of responses at arrival. A cluster of old responses indicates replay attempts or a slow client path.

## 17. Testing the ACS

A test suite for an ACS should include negative cases. The following list is a minimum.

1. A valid response with a correct signature.
2. An unsigned response.
3. A response signed by the wrong key.
4. A response with a mismatched issuer.
5. A response with a different audience.
6. An expired response.
7. A response with a future `NotBefore`.
8. A response with the wrong `Destination`.
9. A response with an unknown `InResponseTo`.
10. A replay of a previously accepted response.
11. A response with a modified attribute value.
12. A response with two assertions and one signed.

Each negative case should produce a rejection and no session. A test that only checks the HTTP status is not enough. Assert that no session cookie was set.

## 18. Learning checklist

You should now be able to do the following.

1. List the steps the ACS performs before creating a session.
2. Explain why the ACS is the highest-risk endpoint.
3. Describe atomic consumption of a request identifier.
4. Name two XML parser protections.
5. List the data that belongs in a local session.
6. Explain why error pages should be generic.
7. Name three negative tests for an ACS.

The ACS also needs a clear policy for encrypted assertions. If the deployment expects encryption, the absence of an `EncryptedAssertion` should be a rejection, not a fallback to cleartext. If encryption is optional, the ACS must still validate a cleartext assertion fully. Decryption keys should be selected by the key identifier in the message, but only among keys the SP owns. A key that does not match any local key is a reason to reject, not to try another key indiscriminately.

Finally, consider the user experience of a failed login. The ACS should not leave the user on a blank page. A generic error with a support reference is better than a stack trace. The support reference should map to internal logs so an administrator can find the exact failure. This keeps the user informed without giving an attacker a validation oracle.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `SAMLResponse` | Base64-encoded response field |
| `RelayState` | Opaque state field |
| `ACS URL` | Declared receiving endpoint |
| `Pending request` | Stored request identifier |
| `Replay cache` | Stores used identifiers |
| `Session index` | Recorded value for logout |
| `Safe parser` | Parser with external entities disabled |
| `Fail closed` | Reject when uncertain |
| `Binding signature` | Not used in POST |
| `XML Signature` | Used in POST |

| Common mistake | Correct approach |
|---|---|
| Accepting a response at any URL | Match the declared ACS |
| Logging full assertions | Log identifiers and results only |
| Redirecting to unvalidated RelayState | Use an allowlist or opaque token |
| Testing only successful logins | Add negative tests |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What is the ACS?

   Answer: The SP endpoint that receives SAML responses.

2. Which binding does it usually use?

   Answer: HTTP POST.

3. What is checked first?

   Answer: The request URL matches a declared ACS endpoint.

4. Why decode with strict base64 validation?

   Answer: To avoid accepting malformed input.

5. Why disable external entities?

   Answer: To prevent file disclosure and network access through XML.

6. What is atomic request consumption?

   Answer: Removing the pending identifier in one operation.

7. When is a session created?

   Answer: Only after every validation step succeeds.

8. Why should error pages be generic?

   Answer: To avoid giving an attacker a validation oracle.

9. What belongs in the session?

   Answer: Local account, IdP, session index, and expiry.

10. Why enforce encryption strictly?

   Answer: To preserve the privacy goal of the deployment.

11. Name one negative test.

   Answer: An assertion signed by the wrong key.

12. Why verify the exact element consumed?

   Answer: A valid signature on another element gives no protection.

## Advanced topics

### Threat analysis

The ACS is the highest-risk endpoint because it turns a message into a login. Threats include forged signatures, replayed assertions, audience confusion, and open redirects through RelayState. XML parser attacks can disclose files or exhaust memory.

A forged signature succeeds when the verifier uses a key from the message. Use only pinned metadata keys. A replay succeeds when time windows are too wide or no request linkage is enforced. Keep windows short and require `InResponseTo`.

Audience confusion occurs when the SP fails to check that the assertion was meant for it. A signature does not answer that question. Compare the audience exactly.

An open redirect occurs when `RelayState` is used as a URL without validation. Use an opaque token or an allowlist.

Parser attacks are mitigated by disabling external entity resolution, bounding input size, and rejecting deep nesting. Treat the base64 field as hostile input.

### Implementation patterns

Keep the ACS small and put all validation in one function. The handler should extract the field, decode it, parse it safely, call the validator, and only then create a session.

Use strict base64 decoding. Use a namespace-aware parser with external entities disabled. Validate the structure before reading values.

Make request consumption atomic. The store operation that retrieves and removes the pending request identifier must be one operation. A two-step read and delete allows a race.

Create the session only after every check passes. Store the local account, IdP identifier, session index, authentication time, and expiry. Set cookie attributes carefully.

Log identifiers and outcomes, not full assertions. Provide a generic error page with a support reference. Keep detailed reasons in internal logs.

### Troubleshooting guide

Start with the URL. Confirm the POST reached a declared ACS endpoint. If not, the request went to the wrong place.

Check the base64 and XML parsing. Malformed input produces parse errors. Confirm the parser is not rejecting a valid document because of namespace settings.

Check the signature. A failure here usually means the wrong key or a signing key change at the IdP. Compare certificate fingerprints.

Check issuer, status, destination, and request linkage in order. Each has a distinct error message in the logs.

If validation succeeds but no session appears, look at account mapping. An unknown NameID format or a failed local lookup can stop session creation.

Intermittent failures usually mean the pending request store is not shared.

### Extended review questions

1. Why is the ACS high risk? Answer: It creates sessions from external messages.
2. What is the first check? Answer: That the URL matches a declared ACS.
3. Why strict base64? Answer: To reject malformed input.
4. Why disable external entities? Answer: To prevent file disclosure.
5. What is atomic consumption? Answer: Removing a pending identifier in one operation.
6. When is a session created? Answer: After all checks pass.
7. What is RelayState? Answer: Opaque state that must be validated.
8. Why generic errors? Answer: To avoid giving an attacker a validation oracle.
9. What belongs in the session? Answer: Account, IdP, index, time, and expiry.
10. Why log outcomes not values? Answer: Values may be personal data.
11. What causes intermittent failures? Answer: State not shared across servers.
12. How do you test the ACS? Answer: With negative cases for each check.

## References

- [OASIS SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Bindings](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Metadata](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
