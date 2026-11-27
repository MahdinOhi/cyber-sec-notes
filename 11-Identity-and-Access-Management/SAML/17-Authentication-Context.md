---
title: Authentication Context
module: Identity and Access Management
category: SAML
difficulty: Advanced
tags:
  - saml
  - authncontext
  - assurance
  - step-up
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Authentication Context
  - OASIS SAML 2.0 Core
---

# Authentication Context

> [!info]+ Key idea
>
> Authentication context records how strongly a user was authenticated. SAML carries it in `AuthnContext` so a service provider can tell whether a login used a password, a smartcard, or another method.

A service provider may need to know not just that a user authenticated, but how. A banking application may require a hardware token. A low-risk portal may accept a password. SAML expresses this with authentication context. This note explains the structures and the request mechanism for step-up authentication.

## 1. AuthnStatement

Authentication context lives inside an `AuthnStatement`. The statement has these attributes.

- `AuthnInstant` — required. The time of the authentication event.
- `SessionIndex` — optional. The IdP's identifier for the session.
- `SessionNotOnOrAfter` — optional. The time when the IdP session ends.

It contains an optional `SubjectLocality` with `Address` and `DNSName` attributes, followed by a required `AuthnContext`.

```xml
<saml:AuthnStatement xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
    AuthnInstant="2026-11-27T17:00:00Z"
    SessionIndex="sid-demo-700"
    SessionNotOnOrAfter="2026-11-27T17:30:00Z">
  <saml:SubjectLocality Address="192.0.2.41"/>
  <saml:AuthnContext>
    <saml:AuthnContextClassRef>
      urn:oasis:names:tc:SAML:2.0:ac:classes:SmartcardPKI
    </saml:AuthnContextClassRef>
    <saml:AuthenticatingAuthority>
      https://idp.example.test/idp
    </saml:AuthenticatingAuthority>
  </saml:AuthnContext>
</saml:AuthnStatement>
```

This example is illustrative and `NOT_TESTED`. The class reference names the authentication method.

## 2. AuthnContext structure

The schema defines `AuthnContext` as a choice.

- One `AuthnContextClassRef`, optionally followed by an `AuthnContextDecl` or an `AuthnContextDeclRef`.
- Or one `AuthnContextDecl` or `AuthnContextDeclRef` without a class reference.
- Then zero or more `AuthenticatingAuthority` elements.

In practice almost every deployment uses only `AuthnContextClassRef`. The declaration forms allow a detailed description of the authentication method but are rarely used.

### 2.1 AuthnContextClassRef

`AuthnContextClassRef` contains a URI that names an authentication context class. The OASIS Authentication Context specification defines a set of standard classes. Vendors may define their own.

Common standard classes include the following.

| Class URI suffix | Meaning |
|---|---|
| `InternetProtocol` | Authentication based on IP address |
| `InternetProtocolPassword` | IP address plus password |
| `Kerberos` | Kerberos authentication |
| `Password` | Password authentication |
| `PasswordProtectedTransport` | Password over a protected transport |
| `PreviousSession` | Reuse of an existing session |
| `X509` | X.509 certificate authentication |
| `Smartcard` | Smartcard authentication |
| `SmartcardPKI` | Smartcard with public key infrastructure |
| `SoftwarePKI` | Software-based public key authentication |
| `MobileOneFactorUnregistered` | Mobile one-factor, unregistered device |
| `MobileTwoFactorUnregistered` | Mobile two-factor, unregistered device |
| `MobileOneFactorContract` | Mobile one-factor, registered device |
| `MobileTwoFactorContract` | Mobile two-factor, registered device |
| `Telephony` | Authentication over a telephone channel |
| `TLSClient` | TLS client certificate |
| `TimeSyncToken` | Time-synchronized token |
| `unspecified` | The method is not specified |

All values are prefixed with `urn:oasis:names:tc:SAML:2.0:ac:classes:`. The table lists suffixes for readability.

### 2.2 AuthenticatingAuthority

`AuthenticatingAuthority` names a system that participated in the authentication. It may appear several times when a chain is involved. The SP should not treat it as proof of identity by itself.

## 3. Requesting an authentication context

An SP can ask for a particular context in `AuthnRequest`. The `RequestedAuthnContext` element is in the protocol namespace. It contains one or more `AuthnContextClassRef` or `AuthnContextDeclRef` elements and an optional `Comparison` attribute.

```xml
<samlp:AuthnRequest xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
    xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
    ID="_req-8001" Version="2.0"
    IssueInstant="2026-11-27T17:05:00Z"
    Destination="https://idp.example.test/sso">
  <saml:Issuer>https://app.example.test/metadata</saml:Issuer>
  <samlp:RequestedAuthnContext Comparison="minimum">
    <saml:AuthnContextClassRef>
      urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport
    </saml:AuthnContextClassRef>
    <saml:AuthnContextClassRef>
      urn:oasis:names:tc:SAML:2.0:ac:classes:SmartcardPKI
    </saml:AuthnContextClassRef>
  </samlp:RequestedAuthnContext>
</samlp:AuthnRequest>
```

This example is illustrative and `NOT_TESTED`. The `Comparison` values defined by the schema are `exact`, `minimum`, `maximum`, and `better`.

| Comparison | Meaning |
|---|---|
| `exact` | The returned context must be one of the listed values |
| `minimum` | At least the strength of a listed value |
| `maximum` | No stronger than a listed value |
| `better` | Stronger than a listed value |

The specification does not define a universal strength ordering for all classes. An IdP and SP must agree on what "stronger" means. `exact` is the least ambiguous choice.

## 4. Step-up authentication

Step-up means asking for stronger authentication when the risk is higher. A typical sequence follows.

1. The user signs in with a password and gets a session.
2. The user asks for a sensitive operation.
3. The SP sends a new `AuthnRequest` with `ForceAuthn="true"` and a requested context such as `SmartcardPKI`.
4. The IdP authenticates again with the stronger method.
5. The IdP issues a new assertion with the stronger context.
6. The SP allows the operation.

The SP must validate the new assertion with the same rigour as the first one. A new `InResponseTo` check is required.

> [!important]+ Context is a claim, not a guarantee
>
> An assertion says the IdP claims a certain authentication method. The SP trusts that claim because the assertion is signed. It cannot independently verify how the IdP authenticated the user. The federation agreement defines what each class means.

## 5. Validation at the SP

The SP checks the following.

1. The `AuthnStatement` exists when authentication is required.
2. `AuthnInstant` is present and reasonable.
3. The `AuthnContext` exists and contains a class or declaration the SP understands.
4. If the SP requested a context, the returned context satisfies the comparison rule.
5. `SessionIndex` is recorded if the SP supports logout.
6. `SessionNotOnOrAfter` is used to cap the local session when present.

If the context is not acceptable, the SP must deny access or start a step-up flow. It must not silently accept a weaker method.

## 6. Inspecting context classes in Python

The following snippet prints the authentication context class from an assertion. It is illustrative and `NOT_TESTED`.

```python
from xml.etree import ElementTree as ET

S = "{urn:oasis:names:tc:SAML:2.0:assertion}"
root = ET.parse("assertion.xml").getroot()

for statement in root.iter(f"{S}AuthnStatement"):
    print("AuthnInstant:", statement.get("AuthnInstant"))
    print("SessionIndex:", statement.get("SessionIndex"))
    ref = statement.find(f".//{S}AuthnContextClassRef")
    print("Context class:", (ref.text or "").strip() if ref is not None else None)
```

Purpose: to read the assurance information carried in an assertion.

Prerequisites: Python 3.9 or later and an assertion file.

Installation: none.

Execution: `python inspect_context.py`.

Expected output format: three labelled lines per authentication statement.

Error handling: malformed XML raises `ParseError`. Missing values print `None`.

Security considerations: the snippet does not validate the signature. A forged context class would be meaningless.

Limitations: declaration-based contexts are not printed.

Testing: `NOT_TESTED`.

## 7. Common mistakes

1. Assuming all IdPs order context classes the same way.
2. Using `better` without a shared strength model.
3. Ignoring the requested context in the response.
4. Treating `unspecified` as equivalent to a strong method.
5. Forgetting to set `ForceAuthn` during step-up.
6. Not recording the session index for logout.

## 8. Relationship to other notes

[[03-Assertion-Basics]] introduces the statement types. [[13-Issuer-and-Subject]] covers other subject details. [[26-Single-Logout-Profile]] uses the session index. [[04-Federation-and-Trust]] explains why the meaning of a class must be agreed in advance.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `AuthnStatement` | Record of authentication |
| `AuthnInstant` | Time of authentication |
| `SessionIndex` | Session identifier |
| `AuthnContext` | Authentication method description |
| `AuthnContextClassRef` | URI naming a method class |
| `AuthenticatingAuthority` | Participating authority |
| `RequestedAuthnContext` | SP request for a method |
| `Comparison` | exact, minimum, maximum, or better |
| `ForceAuthn` | Require fresh authentication |
| `Step-up` | Stronger authentication for risk |

| Common mistake | Correct approach |
|---|---|
| Using better without a shared model | Agree on strength ordering |
| Treating unspecified as strong | Reject it |
| Ignoring the requested context | Validate the returned context |
| Forgetting ForceAuthn during step-up | Set it explicitly |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What does AuthnContext describe?

   Answer: How the user authenticated.

2. Which class ref means a password over TLS?

   Answer: PasswordProtectedTransport.

3. What does exact comparison mean?

   Answer: The returned class must be one of those listed.

4. Why is better ambiguous?

   Answer: There is no universal strength ordering.

5. What is step-up?

   Answer: Asking for stronger authentication for a sensitive action.

6. What does SessionIndex support?

   Answer: Single logout.

7. Is a context class proof of the method?

   Answer: It is a signed claim by the IdP.

8. What does AuthenticatingAuthority record?

   Answer: A system that participated.

9. Can there be several authentication statements?

   Answer: Yes.

10. Why cap the local session with SessionNotOnOrAfter?

   Answer: To avoid outliving the IdP session.

11. What should an SP do with an unacceptable context?

   Answer: Deny or step up.

12. Where is the requested context placed?

   Answer: In the AuthnRequest.

## Deep review of authentication context

The authentication context exists because "the user signed in" is not a precise statement. A password typed over an encrypted connection and a smartcard plus PIN are very different events. An application that treats them as identical cannot apply risk-based policy. SAML solves this by attaching a context class to the authentication statement.

The class is a URI. The OASIS Authentication Context specification defines a set of them, and vendors may define more. When a service provider reads a class it has never seen, it must decide whether to accept it. The conservative answer is no. Accepting an unfamiliar class means accepting an assurance level you have not evaluated.

The request side is equally important. An SP can list acceptable classes in `RequestedAuthnContext`. The `Comparison` attribute changes the meaning of that list. With `exact`, the returned class must be one of the listed values. With `minimum`, the returned class must be at least as strong. With `better`, it must be stronger. The specification does not provide a universal ordering of classes, so `exact` is the most predictable choice.

Step-up authentication is the most common reason to use this machinery. A user signs in with a password for ordinary pages. When they request a sensitive action, the SP sends a new request with `ForceAuthn` set to true and a stronger class requested. The IdP authenticates again and issues a new assertion. The SP must validate that assertion completely, including a new `InResponseTo` check.

Several failure patterns appear in practice. An IdP may claim a strong class while actually using a weak method. No SP-side check detects this; it is a policy and governance issue. An SP may ignore the requested context and accept whatever arrives. Another SP may accept `unspecified` as if it were strong. Both are implementation errors.

The `AuthenticatingAuthority` element can list systems that participated in authentication. It is useful when a chain is involved. It is not proof that those systems behaved correctly. Treat it as context.

`SessionNotOnOrAfter` on the statement limits the IdP session. An SP can use it as an upper bound for its own session. This is good practice because it reduces the window in which a local session outlives the authentication event it came from.

A final point concerns logging. Record the context class with each login. When an incident occurs, those records tell you which authentication methods were used for the affected accounts. Without them, an investigation must guess.

Study questions:

1. Why is a context class needed? Answer: to distinguish authentication methods of different strength.
2. What does `Comparison="exact"` require? Answer: the returned class must be one of the listed classes.
3. Why is `better` hard to implement? Answer: there is no universal strength ordering of all classes.
4. What does `ForceAuthn` request? Answer: fresh authentication regardless of an existing session.
5. What must the SP do with a new step-up assertion? Answer: validate it fully, including request linkage.
6. What class names password authentication over protected transport? Answer: PasswordProtectedTransport.
7. Is the context class proof of the method? Answer: it is a signed claim by the IdP.
8. What is `AuthenticatingAuthority` for? Answer: to name systems that participated.
9. How can SessionNotOnOrAfter be used? Answer: as an upper bound for the local session.
10. Why log the context class? Answer: to support later investigation.

## Further case study: the missing step-up

An application allows a password login for viewing records but requires a smartcard for exporting them. The SP sends `RequestedAuthnContext` with the smartcard class for the export flow. The IdP returns an assertion with a password class instead. The SP ignores the context and allows the export.

The failure is in the SP. A requested context is a requirement, not a suggestion. The returned class must satisfy it. An SP that ignores the returned context cannot enforce step-up.

A second case uses `Comparison="better"` without a shared strength model. The IdP considers its token class better than password but the SP does not. Both behave reasonably by their own definitions and disagree. `exact` avoids this ambiguity.

A third case involves `ForceAuthn`. An SP asks for step-up but forgets to set `ForceAuthn`. The IdP reuses the existing password session and issues a new assertion with the old authentication time. No stronger authentication occurred.

A fourth case involves an unknown class. The IdP issues a vendor-specific class. The SP accepts it because the signature is valid. Nobody evaluated what that class means. The safe action is rejection until the class is mapped to an assurance level.

## Further operational checklist

1. Define which classes your application accepts for each action.
2. Request them explicitly with `RequestedAuthnContext`.
3. Prefer `Comparison="exact"`.
4. Set `ForceAuthn` when fresh authentication is required.
5. Validate the returned class against the policy.
6. Reject unknown classes.
7. Record `AuthnInstant` with each login.
8. Record `SessionIndex` for logout.
9. Cap the local session with `SessionNotOnOrAfter` when present.
10. Log the class for later audit.

## Further worked example

The following Python snippet illustrates context policy. It is teaching code and is `NOT_TESTED`.

```python
S = "{urn:oasis:names:tc:SAML:2.0:assertion}"
ALLOWED = {
    "urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport",
    "urn:oasis:names:tc:SAML:2.0:ac:classes:SmartcardPKI",
}
STRONG = "urn:oasis:names:tc:SAML:2.0:ac:classes:SmartcardPKI"

def context_allows(assertion, require_strong):
    refs = assertion.findall(f".//{S}AuthnContextClassRef")
    if not refs:
        return False
    values = {(r.text or "").strip() for r in refs}
    if not values.issubset(ALLOWED):
        return False
    return STRONG in values if require_strong else True
```

Purpose: to show an explicit local policy over returned classes. Prerequisites: Python 3.9 and an assertion. Installation: none. Execution: call with the assertion and a requirement flag. Expected output: a boolean. Error handling: missing text becomes an empty string and fails the allowlist. Security considerations: signature validation is not shown. Limitations: comparison modes other than exact are not implemented. Testing: `NOT_TESTED`.

## Further integration notes

Authentication context connects to step-up policy in the MFA module, to session bounds in [[09-Single-Logout-Service]], and to validation order in [[37-SAML-Assertion-Validation-Steps]]. The definition of classes belongs to the OASIS Authentication Context specification.

## Further study questions

1. Why does context matter? Answer: It distinguishes authentication methods.
2. Which comparison is most predictable? Answer: exact.
3. Why is better ambiguous? Answer: No universal strength ordering exists.
4. What does ForceAuthn request? Answer: Fresh authentication.
5. What should happen with an unknown class? Answer: Reject.
6. Is a class proof of the method? Answer: It is a signed claim.
7. What does AuthenticatingAuthority record? Answer: Participating systems.
8. Can there be several authentication statements? Answer: Yes.
9. What caps the local session? Answer: SessionNotOnOrAfter.
10. Why log the class? Answer: For audit and incident review.
11. What is step-up? Answer: Stronger authentication for a sensitive action.
12. Who defines class meaning? Answer: The federation and the specification.

## Final review: authentication context

This final section consolidates the operational view of authentication context. It is written for a reader who has finished the earlier sections and wants a compact checklist before applying the material in a lab.

### Threat summary

The main risks in this area are forged or altered messages, replay of captured messages, misrouting to the wrong endpoint, and leakage of sensitive values. Each risk has a matching control. Signatures and pinned keys address forgery. Time windows, request linkage, and replay caches address replay. Exact comparison of endpoint and audience values addresses misrouting. Encryption and careful logging address leakage. A deployment is secure only when all four families of control are present, because a gap in one family is not compensated by strength in another.

### Implementation summary

Use a maintained library for protocol handling. Keep configuration in metadata and keep stable rules in code. Centralize validation so every endpoint applies the same checks. Store all cross-request state in a shared expiring store. Load keys and endpoints at startup and refresh them on a schedule with a staging file and an atomic swap. Emit metrics for successes and for each validation failure reason. These habits make failures visible and reduce the chance that a change introduces a silent gap.

### Verification summary

Test the happy path, then test each rejection condition. A negative test should assert that no session was created, not merely that the request returned. Include cases with malformed XML, wrong keys, wrong issuers, wrong audiences, expired times, missing request linkage, and replayed identifiers. Keep synthetic identities and isolated systems for all testing. Never use production accounts or credentials in a lab.

### Final review questions

1. Why does context matter? Answer: It distinguishes authentication methods.
2. Which comparison is most predictable? Answer: exact.
3. Why is better ambiguous? Answer: No universal strength ordering.
4. What does ForceAuthn request? Answer: Fresh authentication.
5. What about unknown classes? Answer: Reject.
6. Is a class proof of method? Answer: It is a signed claim.
7. What does AuthenticatingAuthority record? Answer: Participating systems.
8. Can there be several statements? Answer: Yes.
9. What caps the local session? Answer: SessionNotOnOrAfter.
10. Why log the class? Answer: For audit.
11. What is step-up? Answer: Stronger authentication for a sensitive action.
12. Who defines class meaning? Answer: The federation and specification.

## Assurance policy trade-offs

Authentication context is a claim about method. The SP trusts it because the IdP signed it. That trust is only as good as the IdP's policy. A federation agreement must state what each class means. Without that agreement, two systems can use the same URI with different expectations.

Requesting a context is not a command. An IdP may return a different class or a failure status. The SP must check the actual value. An SP that ignores the returned class cannot enforce step-up, no matter how carefully it built the request.

The comparison modes exist for flexibility, but `exact` is the most predictable. `minimum`, `maximum`, and `better` depend on a shared ordering of classes. If the federation has not defined that ordering, these modes produce disagreement.

Step-up flows create a second assertion. The SP must validate it fully, including a new request linkage check. Reusing state from the first login for the second assertion is a mistake.

### Additional review questions

1. What is an authentication context class? Answer: A URI naming a method or assurance level.
2. Who signs the class claim? Answer: The IdP.
3. Can a vendor define a class? Answer: Yes.
4. What should an SP do with an unknown class? Answer: Reject it.
5. Which comparison is simplest? Answer: exact.
6. Why is better hard? Answer: No universal ordering.
7. Does RequestedAuthnContext guarantee a method? Answer: No.
8. What does ForceAuthn do? Answer: Requires fresh authentication.
9. What is a step-up flow? Answer: A second authentication with a stronger method.
10. Must the second assertion be revalidated? Answer: Yes.
11. What does AuthnInstant record? Answer: The time of authentication.
12. What does SessionIndex record? Answer: A session identifier for logout.
13. What does SessionNotOnOrAfter cap? Answer: The IdP session.
14. What does AuthenticatingAuthority list? Answer: Participating systems.
15. Should the context be logged? Answer: Yes.
16. Can there be several statements? Answer: Yes.
17. Why agree on class meanings? Answer: To avoid silent assurance mismatch.
18. Is a class proof of the method? Answer: No, it is a signed claim.
19. What is unspecified class? Answer: A class with no stated method.
20. Why reject weak classes for sensitive actions? Answer: To preserve assurance.

## Key takeaways

1. The authentication context is a signed claim about how a user authenticated. It lets an SP distinguish a password login from a stronger method.
2. An SP must define its own policy over classes. It cannot assume that every IdP assigns the same meaning to a class URI.
3. RequestedAuthnContext is a request, not a command. The SP must examine the class that actually arrives in the assertion.
4. The exact comparison mode is the most predictable. Other modes require a shared strength ordering that most federations do not define.
5. ForceAuthn is required when fresh authentication matters. Without it, an IdP may reuse an existing session and report an old authentication time.
6. Step-up authentication creates a second assertion. It must be validated independently, including a new request linkage check.
7. An unknown class should be rejected. Accepting a method nobody evaluated defeats the purpose of an assurance claim.
8. AuthnInstant records when authentication happened. IssueInstant records when the assertion was created. They are not the same.
9. SessionIndex supports single logout. An SP that discards it cannot participate properly in coordinated logout.
10. Log the context class with every login. Those records are the evidence needed during a later incident review.
11. SessionNotOnOrAfter can cap the local session so it does not outlive the IdP session.
12. Treat the context as information protected by a signature, not as an independent guarantee about the user's device or location.

## References

- [OASIS SAML 2.0 Authentication Context](https://docs.oasis-open.org/security/saml/v2.0/saml-authn-context-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML Protocol Schema](https://docs.oasis-open.org/security/saml/v2.0/saml-schema-protocol-2.0.xsd) — OASIS. 12 September 2005. Accessed 2026-11-27.
- [OASIS SAML Assertion Schema](https://docs.oasis-open.org/security/saml/v2.0/saml-schema-assertion-2.0.xsd) — OASIS. 12 September 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
