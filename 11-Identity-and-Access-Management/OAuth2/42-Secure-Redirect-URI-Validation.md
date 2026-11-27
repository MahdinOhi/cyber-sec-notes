---
title: Secure Redirect URI Validation
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth-2.0
  - redirect-uri
  - implementation
  - validation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Secure Redirect URI Validation

> [!info]+ Key idea
>
> Secure redirect URI validation means using a fixed configured callback, comparing the full string exactly, and never accepting a destination supplied by the user. The implementation is short; the operational discipline around registration is what makes it work.

## 1. Introduction

[[21-Redirect-URI-Validation]] explains why exact matching is required. This note shows how to implement it in Python and JavaScript applications and how to review the configuration around it.

The guiding rule is simple: the redirect URI is configuration, not input. A client that derives it from a query parameter, a form field, or a referrer has already lost the control.

## 2. Implementation patterns

### 2.1 Fixed configuration

```python
import os
from urllib.parse import urlencode

REDIRECT_URI = os.environ["OAUTH_REDIRECT_URI"]


def authorization_url(state: str, challenge: str) -> str:
    params = {
        "response_type": "code",
        "client_id": os.environ["OAUTH_CLIENT_ID"],
        "redirect_uri": REDIRECT_URI,
        "scope": "read:profile",
        "state": state,
        "code_challenge": challenge,
        "code_challenge_method": "S256",
    }
    return os.environ["OAUTH_AUTHORIZE_URL"] + "?" + urlencode(params)
```

Explanation: `REDIRECT_URI` is loaded once from the environment. No request parameter can influence it. `urlencode` applies correct percent encoding. Dependencies: Python standard library. This is `NOT_TESTED` here.

### 2.2 Exact comparison helper

```python
import hmac
from typing import Iterable


def exact_match(candidate: str, registered: Iterable[str]) -> bool:
    return any(hmac.compare_digest(candidate, allowed) for allowed in registered)
```

Explanation: the helper compares whole strings in constant time. It performs no normalisation, no lowercasing, and no wildcard expansion. Dependencies: Python standard library. This is `NOT_TESTED` here.

### 2.3 Express route

```javascript
const REDIRECT_URI = process.env.OAUTH_REDIRECT_URI;

app.get("/login", (req, res) => {
  const url = new URL(process.env.OAUTH_AUTHORIZE_URL);
  url.searchParams.set("client_id", process.env.OAUTH_CLIENT_ID);
  url.searchParams.set("redirect_uri", REDIRECT_URI);
  url.searchParams.set("response_type", "code");
  url.searchParams.set("state", req.session.oauthState);
  url.searchParams.set("code_challenge", req.session.challenge);
  url.searchParams.set("code_challenge_method", "S256");
  res.redirect(url.toString());
});
```

Explanation: the redirect URI comes from configuration. Dependencies: Express and a session middleware. This is `NOT_TESTED` here.

## 3. Registration hygiene

A redirect URI is a durable asset. Keep an inventory with these fields:

| Field | Purpose |
|---|---|
| Exact URI string | What the server compares |
| Owner | Who to contact about changes |
| Environment | Production, staging, or development |
| Authorization server | Which provider uses it |
| Retirement date | When it should be removed |

Review the inventory quarterly. Remove unused entries. Confirm that no entry points to a path that redirects based on input.

## 4. Validation on the callback

The client callback should accept only the expected HTTP method, validate state before any token exchange, check `iss` when present for multi-provider clients, avoid forwarding to a user-supplied destination, and set a restrictive Referrer-Policy. See [[20-State-Parameter]] and [[28-CSRF-and-Open-Redirectors]].

## 5. Background and requirements

RFC 6749 required the authorization server to ensure that the redirect URI matched a registered value, but it left room for interpretation. Implementations added wildcards and prefix checks. RFC 9700 (BCP 240, January 2025) removed the ambiguity by requiring exact string matching and warning against open redirectors. The rule applies to both sides: the client uses a fixed value and the authorization server compares the whole string.

## 6. Worked example of a staging wildcard

The following lab uses synthetic hosts and a local server.

Setup: a developer registers `https://staging.example.test/*` so that several feature branches can use one client registration.

Step 1: an attacker finds a page on the staging host that redirects based on a query parameter.

Step 2: the attacker asks the authorization server to send a code to that page. The wildcard matches, the page forwards the code to the attacker, and the attacker exchanges it.

Step 3: the team replaces the wildcard with exact strings for each branch and removes the redirector page. The same request is now rejected at the authorization endpoint.

Step 4: the team adds a registration review step so that new URIs are checked for forwarding behaviour.

Record status codes only. Do not point the test at a real provider.

## 7. Validation checklist

1. Are all registered redirect URIs exact strings?
2. Does every client send the parameter explicitly?
3. Does the client take the value from configuration?
4. Is the callback path dedicated and non-forwarding?
5. Is there an owner for each registration?
6. Are unused registrations retired?
7. Are native clients using loopback or claimed HTTPS URIs?
8. Does the server reject wildcards?
9. Are multi-provider clients using per-issuer callbacks?
10. Are rejected redirect attempts logged?

A "no" on items 1 or 3 should block deployment.

## 8. Common mistakes and misconceptions

- Building the callback from the incoming request host.
- Accepting `redirect_uri` from the login link.
- Registering `http://localhost` wildcards in production.
- Normalising URLs before comparison.
- Forgetting that percent encoding is part of the string.

## 9. Summary

Keep the redirect URI in configuration, send it explicitly, compare full strings exactly, and maintain a registration inventory. Combine with state, PKCE, and issuer checks for a complete callback defence.

## 8. Detailed registration workflow

A redirect URI registration should have an owner, an environment, and an expiry. The owner is the team responsible for the application. The environment distinguishes production from staging and development. The expiry supports automatic retirement of temporary registrations.

Before a new URI is registered, review the path. It must be a dedicated callback handler that does not redirect based on request parameters. It must use HTTPS for web clients. It must not point to a wildcard or a pattern. For native clients, confirm that the loopback or claimed HTTPS form follows RFC 8252.

After registration, add a test that submits the URI in an authorization request and confirms acceptance. Add a negative test with a one-character difference and confirm rejection. Record both results with dates. This is evidence for later audits.

When an application is retired, remove its redirect URIs. A stale registration pointing at a host that no longer belongs to the organisation can be taken over. Monitor DNS for registered hosts and alert when a registration has no owner.

## 9. Multi-provider clients

A client that supports several authorization servers should use a separate callback path for each. A code from one provider then cannot be delivered to another provider's handler. The path is part of the transaction record created before the redirect.

If a shared callback is unavoidable, bind the transaction to state and store the expected issuer with it. Check the RFC 9207 `iss` parameter when present. Never derive the provider from a query parameter in the callback URL. See [[27-Mix-Up-Attacks]].

## 10. Native application considerations

RFC 8252 describes OAuth 2.0 for native apps. A desktop application should use a loopback redirect URI on an ephemeral port. It binds only to the loopback interface and stops listening as soon as it receives the response. A long-running listener on a predictable port lets a local process inject a response.

Mobile applications should use a claimed HTTPS URI or a platform-provided mechanism. An unclaimed custom scheme can be registered by a malicious application. Verify the current platform guidance before deployment, because these rules change.

## 11. Worked example of a staging wildcard

The following lab uses synthetic hosts and a local server.

Setup: a developer registers `https://staging.example.test/*` so that several feature branches can use one client registration.

Step 1: an attacker finds a page on the staging host that redirects based on a query parameter.

Step 2: the attacker asks the authorization server to send a code to that page. The wildcard matches, the page forwards the code to the attacker, and the attacker exchanges it.

Step 3: the team replaces the wildcard with exact strings for each branch and removes the redirector page. The same request is now rejected at the authorization endpoint.

Step 4: the team adds a registration review step so that new URIs are checked for forwarding behaviour.

Record status codes only. Do not point the test at a real provider.

## 12. Validation checklist

1. Are all registered redirect URIs exact strings?
2. Does every client send the parameter explicitly?
3. Does the client take the value from configuration?
4. Is the callback path dedicated and non-forwarding?
5. Is there an owner for each registration?
6. Are unused registrations retired?
7. Are native clients using loopback or claimed HTTPS URIs?
8. Does the server reject wildcards?
9. Are multi-provider clients using per-issuer callbacks?
10. Are rejected redirect attempts logged?

A "no" on items 1 or 3 should block deployment.

## 13. Testing redirect validation in a lab

- Send the correct URI and expect success.
- Add a trailing slash and expect rejection.
- Change the port and expect rejection.
- Use a wildcard and expect rejection.
- Use another client's registered URI and expect rejection.
- Confirm that the client ignores a user-supplied `redirect_uri`.
- Confirm that the callback handler performs no forwarding.

Record status codes and reason categories only. These are `NOT_TESTED` procedures here.

## 14. Common mistakes and misconceptions

- Building the callback from the incoming request host.
- Accepting `redirect_uri` from the login link.
- Registering `http://localhost` wildcards in production.
- Normalising URLs before comparison.
- Forgetting that percent encoding is part of the string.

## 15. Summary

Keep the redirect URI in configuration, send it explicitly, compare full strings exactly, and maintain a registration inventory. Combine with state, PKCE, and issuer checks for a complete callback defence.

## 16. Verification matrix

| Check | Expected result | Failure meaning |
|---|---|---|
| Exact registered URI | Accepted | Baseline works |
| Trailing slash added | Rejected | Normalisation occurring |
| Different port | Rejected | Partial comparison |
| Wildcard registration | Rejected | Pattern matching allowed |
| Another client's URI | Rejected | URI not bound to client |
| User-supplied `redirect_uri` | Ignored by client | Open redirector risk |
| Callback with extra params | No forwarding | Redirector on callback |

Record status codes only. These are `NOT_TESTED` procedures here.

## 17. Case study: the lost staging host

A client registers `https://old-staging.example.test/callback`. The staging environment is retired and the DNS record is deleted. An attacker registers the name and points it at their own host. The authorization server still matches the exact string and sends codes to the attacker. The fix is a registration inventory with owners and retirement dates, plus monitoring of registered hosts. Exact matching cannot detect a host that changed hands.

## 18. Case study: the framework-generated callback

A framework derives the callback URL from the incoming request host and path. A reverse proxy forwards `http://` URLs while the registered URI uses `https://`. Every callback fails exact matching. The fix is to configure the callback explicitly from environment variables rather than deriving it from request properties.

## 19. Operational playbook

Review the redirect URI inventory quarterly. For each entry, confirm the owner, the environment, and that the path does not forward based on input. Remove entries for retired applications. Add a negative test for each new registration that changes one character and confirms rejection.

Native applications need special attention. Confirm the loopback binding is restricted to the local interface and the listener stops after the response. Confirm a claimed HTTPS scheme is used on mobile rather than an unclaimed custom scheme. Check current platform guidance because it changes.

## 20. Summary

Keep the redirect URI in configuration, send it explicitly, compare full strings exactly, and maintain a registration inventory. Combine with state, PKCE, and issuer checks for a complete callback defence.

## 21. Threat model of redirect handling

Spoofing: an attacker who supplies a redirect URI tries to receive a code. Exact registration matching prevents it. Tampering: a modified URI must be rejected. Repudiation: log rejected redirect attempts with the requested string and a timestamp. Information disclosure: a code in a URL can leak through history and referrers; use a dedicated callback page with a restrictive Referrer-Policy. Denial of service: a flood of invalid authorization requests should be rate limited. Elevation of privilege: an open redirector on the client domain converts a valid registration into a code leak.

## 22. Registration decision record

Record the fields required for every registration and the approval steps.

```yaml
exact_string: required
owner: required
environment: production|staging|development
scheme: https for web clients
path: dedicated callback handler
wildcards: forbidden
retirement_date: required for temporary entries
multi_provider: separate callback per issuer
native_form: loopback or claimed https
```

Explanation: the record makes reviews consistent. A new registration that cannot fill every required field is rejected.

## 23. Migration from wildcards

Inventory every wildcard registration. For each, list the applications that rely on it and register an exact URI for each. Deploy the client change that sends the exact value. Remove the wildcard only after all clients have switched and monitoring shows no rejected requests. Keep the old registration for a short overlap if the product supports both, then delete it. Record the dates in the inventory.

## 24. Practice questions with answers

Question one: why not compare only the host? Answer: an attacker can use a host that starts or ends with the expected string, such as `app.example.test.evil.example.net`. Compare the full registered string exactly, including scheme, port, path, and encoding.

Question two: what is wrong with accepting `redirect_uri` from a login link? Answer: it turns the client into a helper for open redirectors. An attacker can supply their own destination. The value must come from configuration.

Question three: why remove a registration when an application is retired? Answer: if DNS for the registered host changes hands, the authorization server keeps sending codes to that exact string, now controlled by an attacker. Exact matching cannot detect the change.

Question four: what exception exists for desktop applications? Answer: RFC 8252 allows a loopback redirect URI with a varying port. The application binds only to loopback and stops listening after the response. It is a narrow exception, not a general wildcard permission.

## 25. Summary

Keep the redirect URI in configuration, send it explicitly, compare full strings exactly, and maintain a registration inventory. Combine with state, PKCE, and issuer checks for a complete callback defence.

## 26. Final review checklist

1. Register exact strings with no wildcards or patterns.
2. Assign an owner and environment to every registration.
3. Send the redirect URI explicitly from client configuration.
4. Never accept a redirect URI from user input.
5. Use HTTPS for web clients.
6. Use a dedicated callback path that never forwards based on input.
7. Validate state before any token exchange on that path.
8. Check the issuer parameter for multi-provider clients.
9. Use per-issuer callback paths where possible.
10. Retire registrations when applications are decommissioned.
11. Use loopback or claimed HTTPS URIs for native clients.
12. Test exact matching with positive and one-character-different negative cases.

A failure on items 1 or 4 should block deployment.

## 27. Summary

Keep the redirect URI in configuration, send it explicitly, compare full strings exactly, and maintain a registration inventory. Combine with state, PKCE, and issuer checks for a complete callback defence.

## 30. Additional case study: hostname takeover

A company registers `https://legacy-app.example.test/callback` for a retired application. The DNS record is removed during a cleanup. Months later an attacker notices the name is unregistered and registers it, pointing it at a host they control. The authorization server still matches the exact URI string and sends codes there. The attacker obtains tokens for every client that still uses that registration.

Exact matching did its job: it compared the string correctly. The failure was operational. A registration is a durable claim about control of a hostname. When control changes, the claim becomes false. The fix is an inventory with owners and retirement dates, plus monitoring that alerts when a registered hostname stops resolving to an expected address.

## 31. Additional case study: reverse proxy rewrite

A web client configures its callback as `https://app.example.test/oauth/callback`. A reverse proxy rewrites paths and strips a prefix, so the framework generates `https://app.example.test/callback` when building redirect URLs. Every authorization request is rejected by exact matching. The fix is to configure the callback explicitly from environment variables and never derive it from the incoming request or a framework helper.

## 32. Additional case study: percent encoding

A client registers `https://app.example.test/a b/callback` with a literal space. The authorization request encodes the space as `%20`. The authorization server compares the raw registered string with the encoded request string and rejects it. The fix is to register the URI in its canonical encoded form and to send exactly that form. Percent encoding is part of the string, not a transport detail to be normalised away.

## 33. Summary

Keep the redirect URI in configuration, send it explicitly, compare full strings exactly, and maintain a registration inventory. Combine with state, PKCE, and issuer checks for a complete callback defence.

## 34. Closing note on operational ownership

The hardest part of redirect URI validation is not the comparison; it is keeping the registration list accurate over years. Applications are renamed, hosts are retired, and teams change. A registration with no owner will outlive everyone who understood why it was created. Give every entry an owner, a review date, and a purpose. Review the list on a fixed schedule and remove anything that cannot be justified in one sentence. This operational discipline is what turns an exact-matching rule into a durable control.

## 35. Summary

Keep the redirect URI in configuration, send it explicitly, compare full strings exactly, and maintain a registration inventory. Combine with state, PKCE, and issuer checks for a complete callback defence.

## 36. Practical implementation checklist with explanations

The following checklist expands each review item into a short explanation.

Register exact strings. A wildcard, prefix, or regular expression lets an attacker choose a destination that the pattern accepts but the client never intended.

Assign an owner. A registration without an owner cannot be reviewed or retired.

Send the value explicitly. A client that omits the parameter relies on server defaults, which change when the client registers a second URI.

Take the value from configuration. A client that derives it from the request lets an attacker choose the destination.

Use HTTPS. Plain HTTP exposes the code to anyone on the network path.

Use a dedicated callback. A path that forwards based on input turns a correct registration into a code leak.

Validate state on that path. Exact matching controls delivery; state controls acceptance.

Check the issuer. For multi-provider clients, an issuer value identifies which server produced the response.

Use per-issuer paths. A separate callback per provider prevents delivery to the wrong handler.

Retire stale entries. A registration for a hostname that changed hands sends codes to an attacker.

Handle native clients correctly. Loopback and claimed HTTPS URIs follow RFC 8252; unclaimed custom schemes do not.

Test both directions. A positive test proves the configuration works; a one-character negative test proves matching is exact.

## 37. Final note on depth

Redirect URI validation is often described in one sentence, but it spans registration, client configuration, server comparison, and ongoing ownership. A correct comparison against a stale or attacker-controlled registration is not a defence. Reviewers should trace one authorization request from the client configuration to the registration inventory and confirm that every point agrees. See [[21-Redirect-URI-Validation]] for the threat analysis and [[28-CSRF-and-Open-Redirectors]] for the related browser controls.

## 38. Summary

Keep the redirect URI in configuration, send it explicitly, compare full strings exactly, and maintain a registration inventory. Combine with state, PKCE, and issuer checks for a complete callback defence.

## 39. Final note on development environments

Developers often register `http://localhost:3000/callback` and assume the loose rule is harmless because it is local. It becomes harmful when the same registration is copied into a production configuration, or when a wildcard is used to support several local ports. Keep development registrations separate from production ones. Use different client identifiers per environment so a development change cannot affect production. Delete local registrations when a project ends.

## 40. Summary

Keep the redirect URI in configuration, send it explicitly, compare full strings exactly, and maintain a registration inventory. Combine with state, PKCE, and issuer checks for a complete callback defence.

## 41. Final note on reviews

Make redirect URI review a named step in the deployment checklist. A change to a registration is a change to a security boundary, not a routine configuration edit. Record who approved it and why, and keep the approval with the inventory entry so an auditor can trace the history.

## 42. Final note on automation

Automate the checks where possible. A script can compare the registered URI with the client configuration and flag a mismatch. A test can submit a URI with a trailing slash and assert rejection. Automation catches drift that a human review misses, especially after a hurried release. Keep the script in version control with the deployment configuration so it travels with the change it validates.

## References

- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 6749 — The OAuth 2.0 Authorization Framework, Section 3.1.2.3](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 8252 — OAuth 2.0 for Native Apps](https://www.rfc-editor.org/rfc/rfc8252) — IETF. Accessed 2026-11-27.
- [RFC 9207 — OAuth 2.0 Authorization Server Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF. Accessed 2026-11-27.
- [OWASP — Unvalidated Redirects and Forwards Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
