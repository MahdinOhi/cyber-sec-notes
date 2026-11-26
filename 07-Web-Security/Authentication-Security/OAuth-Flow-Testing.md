---
title: OAuth Flow Testing
aliases:
  - OAuth Security Testing
  - OAuth Flow Validation Tests
tags:
  - web-security
  - authentication
  - oauth
  - testing
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# OAuth Flow Testing

> [!info]+ Key idea
>
> OAuth flow testing checks each validation step in a local authorization server and client: redirect URIs, state, PKCE, code reuse, token audience, and scope enforcement. Every negative case must be rejected.

## 1. Fundamentals

### 1.1 What is tested

An OAuth deployment has several validation points. Testing confirms that each one rejects malformed or hostile input. The main areas are redirect URI matching, state correlation, PKCE verification, single-use codes, client authentication, scope enforcement, and token audience. See [[OAuth-Security-Threats]] and [[Authorization-Code-Flow]].

### 1.2 Why it matters

OAuth failures are implementation flaws, not protocol math. A missing state check or a loose redirect match leads directly to code theft or login cross-site request forgery. A test suite turns each threat into an executable check.

### 1.3 Simple example

A tester sends an authorization request with a redirect URI that differs by a trailing slash. The server accepts it. That is a finding. The fix is exact registration and comparison.

### 1.4 Terminology

- Negative test: a request that should be rejected.
- Correlation value: state or nonce used to bind a response to a request.
- Code verifier: the PKCE secret presented at the token endpoint.
- Audience restriction: binding a token to one API.

### 1.5 Safety boundary

Run a local authorization server and client on `127.0.0.1`. Use dummy users and clients. Do not send crafted requests to a public provider.

## 2. Architecture and Technical Internals

### 2.1 Test points in the flow

```mermaid
flowchart LR
  A["Authorization Request"] --> B["Redirect Check"]
  B --> C["State and PKCE Storage"]
  C --> D["Callback"]
  D --> E["State Check"]
  E --> F["Token Exchange"]
  F --> G["Verifier and Redirect Check"]
  G --> H["Token Audience Check"]
```

Each box is a test point. A negative case at any point should be rejected.

### 2.2 Local lab components

A minimal lab needs a local authorization server with authorize and token endpoints, a local client with a callback, and a local resource server. Use fixed ports so URIs are stable.

### 2.3 Negative cases by stage

- Authorization: unregistered redirect, wildcard redirect, unknown scope, missing `response_type`.
- Callback: wrong state, missing state, injected code.
- Token: wrong verifier, missing verifier, mismatched redirect URI, reused code, missing client authentication.
- Resource: wrong audience, wrong scope, expired token, token in URL.

### 2.4 Recording evidence

Record the request, the expected response, and the observed response for each case. Do not paste output from documentation. Mark any case that could not be run.

### 2.5 Automation

A small Python harness can hold all cases and assert the expected status codes. Run it after every configuration change.

## 3. Security Analysis

### 3.1 Root causes

Failures come from loose matching, missing correlation, optional PKCE, long code lifetime, and absent token checks.

### 3.2 Impact

A failure can leak a code, allow login cross-site request forgery, or permit token replay at another API.

### 3.3 Detection

Negative tests are the detection mechanism. A passing negative test confirms a control. A failing one is a finding.

### 3.4 Prevention

Use exact matching, require state and PKCE, single-use codes, short code lifetime, client authentication, and full token validation.

### 3.5 Limitations

A local lab cannot reproduce every multi-provider mix-up scenario. Document that limitation.

## 4. Practical Implementation

### 4.1 Testing redirect matching

```python
import requests

base = "http://127.0.0.1:9000"
registered = "http://127.0.0.1:8000/callback"
variants = [
    registered,
    registered + "/",
    registered.replace("8000", "8001"),
    "http://127.0.0.1.evil.local/callback",
]
for uri in variants:
    r = requests.get(
        base + "/authorize",
        params={
            "response_type": "code",
            "client_id": "local-client",
            "redirect_uri": uri,
            "scope": "read",
            "state": "test-state",
        },
        allow_redirects=False,
    )
    print(uri, r.status_code)
```

Explanation: the script tries several redirect URIs and prints status codes. Dependency is `requests`. Expected behavior is acceptance for the exact URI and rejection for all others.

### 4.2 Testing state validation

```python
def test_state(cookie_client, callback_url):
    response = cookie_client.get(
        callback_url,
        params={"code": "EXAMPLE-CODE", "state": "wrong-state"},
        allow_redirects=False,
    )
    assert response.status_code in (400, 401, 403)
```

Explanation: the function asserts that a wrong state is rejected. Expected behavior is no assertion failure. A common error is to follow redirects, which hides the rejection.

### 4.3 Vulnerable and corrected PKCE enforcement

Here is a vulnerable token handler.

```python
# Vulnerable: verifier is optional.
def vulnerable_token_check(code, verifier, stored_challenge):
    return True
```

Here is the corrected handler.

```python
# Corrected: a verifier is required and compared to the stored challenge.
import base64, hashlib, hmac

def safe_token_check(code, verifier, stored_challenge):
    if not stored_challenge or not verifier:
        return False
    digest = hashlib.sha256(verifier.encode("ascii")).digest()
    computed = base64.urlsafe_b64encode(digest).rstrip(b"=").decode()
    return hmac.compare_digest(computed, stored_challenge)
```

### 4.4 Lab verification checklist

1. Exact redirect accepted, variants rejected.
2. Missing or wrong state rejected at callback.
3. Wrong or missing verifier rejected at token endpoint.
4. Code reuse rejected.
5. Redirect mismatch at token endpoint rejected.
6. Token with wrong audience rejected at resource server.
7. Token with wrong scope rejected.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Multi-provider clients

A client that supports several issuers should be tested for issuer binding. Confirm that a response from one issuer cannot complete a flow started with another. See [[OAuth-Security-Threats]].

### 5.2 Metadata validation

Test that discovery documents with a mismatched issuer are rejected. See [[UserInfo-and-Discovery]].

### 5.3 Continuous testing

Add the negative suite to continuous integration. Run it against a local test deployment on every change to client or server configuration.

### 5.4 Standards context

RFC 6749, RFC 7636, and RFC 6819 define the behavior under test. OWASP provides an OAuth cheat sheet.

## 6. Worked Examples and Deeper Analysis

### 6.1 A loose redirect match

A server uses `startswith` for redirect validation. The tester supplies a URI that begins with the registered value but ends elsewhere. The server accepts and sends the code. The fix is exact comparison.

### 6.2 Missing state

A client accepts a callback with any state. The tester injects a code from a different session. The client associates the wrong account. The fix is a random session-bound state.

### 6.3 PKCE not enforced

The server stores challenges but does not check them. The tester redeems a code without a verifier. The fix is to require the verifier for every code flow.

### 6.4 Testing locally

1. Start a local authorization server and client.
2. Run the redirect variants.
3. Test wrong state and wrong verifier.
4. Reuse a code.
5. Send a token with the wrong audience to a local API.
6. Record observed results.

### 6.5 Common errors

- Testing only the happy path. Fix: include negative cases.
- Following redirects. Fix: disable them.
- Using public providers. Fix: use localhost only.
- Claiming success without evidence. Fix: record actual responses.

## 7. Test Case Checklist

1. Redirect URI variants rejected.
2. State validated on success and error callbacks.
3. PKCE verifier required and checked.
4. Codes single use and short lived.
5. Redirect URI checked again at token endpoint.
6. Client authentication enforced for confidential clients.
7. Scope allowlist enforced.
8. Token audience and scope checked at resource server.
9. Logs record validation failures.

## 8. Final Notes

OAuth security is a chain of checks. A test suite that exercises each negative case is the most reliable way to keep the chain intact as code changes.

## 9. Extended Discussion

### 9.1 Test data management

Keep test clients, users, and codes in a separate database. Reset it between runs so a consumed code does not affect the next test. Label all values as examples.

### 9.2 Error response consistency

A server should not reveal whether a code exists through error messages. Test that an unknown code and an expired code produce similar responses.

### 9.3 Timing checks

A constant-time comparison is useful for verifiers and state values. A local test cannot reliably prove constant time, but code review can confirm the library function used.

### 9.4 Reporting

A finding should name the flow stage, show the request, and state the control that failed. Suggest a specific fix such as exact redirect comparison or mandatory PKCE.

## 10. Deep Dive

### 10.1 Preparing the lab

Start a local authorization server on one port, a client on another, and a resource server on a third. Register the client with one exact redirect URI. Configure a test user with a known password. Keep all values in a configuration file so the tests can be rerun after a restart.

### 10.2 Testing redirect matching thoroughly

Exact matching rejects a URI that differs by a trailing slash, a port, a host, a scheme, or a path. A tester should generate each variant and confirm rejection at the authorization endpoint. Then complete a flow with the correct URI and attempt the token exchange with a different URI. The server must reject that too. See [[Redirect-URI-Validation]].

### 10.3 Testing state handling

State must be random, bound to the session, and checked on both success and error callbacks. Generate a flow, then call the callback with a different state and confirm rejection. Call the callback twice with the same state and confirm the second fails. These tests cover login cross-site request forgery and replay. See [[State-and-Nonce]].

### 10.4 Testing PKCE enforcement

Generate a verifier and challenge, start a flow, and redeem the code with the correct verifier. Then repeat with a wrong verifier and with no verifier. Both must fail. Confirm that the challenge uses `S256` and that the server rejects `plain`. See [[PKCE]].

### 10.5 Testing code properties

Confirm that a code cannot be redeemed twice. Confirm that a code from one client cannot be redeemed by another client. Confirm that a code expires. These tests verify the single-use and binding properties that limit interception damage.

### 10.6 Testing client authentication

For a confidential client, confirm that the token endpoint rejects a request with no credentials and with a wrong secret. For a public client, confirm that no secret is required and that PKCE is enforced instead.

### 10.7 Testing scopes and audience

Register a client with a narrow scope. Request a broader scope and confirm rejection. Obtain a token and send it to a resource server expecting a different audience. Confirm rejection. See [[OAuth-Scopes-and-Consent]].

### 10.8 Recording results

Keep a table with the case name, request, expected result, and observed result. Mark cases that could not be run. Do not copy output from documentation. This table becomes the evidence that the deployment was tested.

### 10.9 Common errors

- Following redirects during tests. Fix: disable them.
- Using a public provider. Fix: use localhost.
- Testing only the happy path. Fix: include negative cases.

### 10.10 Reporting

A finding should name the flow stage, show the local request, and identify the missing control. Suggest a specific fix such as exact redirect comparison or mandatory PKCE.

## 11. Extended Material

### 11.1 Test coverage map

Create a table mapping each flow stage to its negative cases. Authorization stage: unregistered redirect, unknown scope, wrong response type. Callback stage: wrong state, missing state, injected code. Token stage: wrong verifier, wrong redirect, reused code, missing client authentication. Resource stage: wrong audience, wrong scope, expired token. This map makes coverage visible and guides retesting after changes.

### 11.2 Redirect URI details

Exact matching rejects a trailing slash, a different port, a different host, a different scheme, and an encoded variant. A tester should try all of them. Confirm the check at both the authorization endpoint and the token endpoint. A server that checks only one location leaves a gap. See [[Redirect-URI-Validation]].

### 11.3 State handling details

State must be random, session-bound, and single use. A tester should confirm that two authorization requests produce different state values. Confirm that an error callback with a wrong state is rejected. Confirm that a reused state fails. These checks cover login cross-site request forgery.

### 11.4 PKCE details

The verifier is generated by the client and never sent in the authorization request. The challenge is derived from it. A tester should confirm that the token endpoint rejects a wrong verifier and a missing verifier. Confirm that `plain` is rejected if policy requires `S256`. See [[PKCE]].

### 11.5 Code lifetime and reuse

A short-lived single-use code limits interception damage. A tester should redeem a code twice and confirm the second fails. Confirm that a code from one client cannot be redeemed by another. Confirm that an expired code fails.

### 11.6 Client authentication and scopes

A confidential client must authenticate at the token endpoint. Test missing and wrong credentials. A public client uses PKCE instead. Test that a client cannot request a scope outside its registration and that the token contains only approved scopes.

### 11.7 Token validation at the resource server

The resource server must verify signature, issuer, audience, expiry, and scope. A tester should send a valid token to a resource server that expects a different audience and confirm rejection. Send a token with an insufficient scope and confirm rejection.

### 11.8 Evidence and honesty

Record each case with its observed result. Do not copy output from documentation. Mark cases that could not be run. This discipline makes the test report trustworthy.

### 11.9 Common errors

- Testing only the happy path. Fix: include negative cases.
- Following redirects. Fix: disable them.
- Using a public provider. Fix: localhost only.

### 11.10 Reporting

A finding should name the flow stage, show the local request, and identify the missing control. Suggest a specific fix.

### 11.11 Final checklist and reflection

1. Use a local authorization server, client, and resource server.
2. Register exact redirect URIs and test variants.
3. Require and validate state on every callback.
4. Require PKCE and verify the verifier.
5. Enforce single-use and short-lived codes.
6. Authenticate confidential clients at the token endpoint.
7. Enforce scope allowlists.
8. Check audience and scope at the resource server.
9. Record evidence and mark untested cases.

A final reflection: OAuth security is a set of small checks applied consistently. The protocol itself is flexible, so the deployment decides the strength. A negative test suite turns that flexibility into a predictable, reviewable configuration.

### 11.12 Additional study questions

1. Why check the redirect URI at both endpoints? The first check protects the user, the second binds the code.
2. Why validate state on error callbacks? An error response can also be injected.
3. Why require PKCE even for confidential clients? It adds a per-request proof beyond the static secret.
4. Why make codes single use? It limits the value of an intercepted code.
5. Why check audience at the resource server? A token for another API must not work here.

A student should also consider recording evidence. Each case needs a request, an expected result, and an observed result. Mark untested cases honestly.

### 11.13 Final reflection

OAuth security lives in details that are easy to implement and easy to omit. A negative suite turns each detail into a repeatable check.

### 11.14 Final comparison table

| Stage | Negative case | Expected result |
|---|---|---|
| Authorization | Unregistered redirect | Reject |
| Callback | Wrong state | Reject |
| Token | Wrong verifier | Reject |
| Token | Reused code | Reject |
| Resource | Wrong audience | Reject |
| Resource | Insufficient scope | 403 |

Use this table as the outline for a local test report. Record the observed result for each row.

### 11.15 Last reminder

Exact matching is the theme of OAuth defense. Redirect URIs, state values, audiences, and scopes all require exact comparison. A substring or prefix check is usually a bug.

### 11.16 Additional worked scenario

A tester completes a normal code flow and records every parameter. They then replay the same flow with one parameter changed at a time. Changing the redirect URI by a trailing slash must fail. Changing the state must fail. Changing the verifier must fail. This method isolates each validation step.

A second scenario tests the token endpoint directly. The tester redeems a valid code, then redeems it again and confirms failure. They redeem it with a different client ID and confirm failure. They redeem it with a mismatched redirect URI and confirm failure. These cases verify code binding.

A third scenario tests the resource server. The tester sends the valid token with a wrong audience and confirms rejection. They send it to an endpoint requiring a different scope and confirm a 403 response. This confirms that the API enforces the token contents.

### 11.17 Closing thought

A local OAuth lab is the best way to learn the protocol. Seeing each rejection makes the purpose of every parameter concrete.

### 11.18 Final note

Configuration changes are a common source of OAuth regressions. Rerun the negative suite after changing redirect registrations, scopes, or client authentication methods.

### 11.19 Closing remark

The value of a local lab is that every rejection can be observed directly. Use it to teach each parameter's purpose before touching a real provider.

### 11.20 Final thought

Keep a copy of the negative suite next to the client configuration. It is the clearest record of what the deployment is supposed to enforce.

### 11.21 Final reminder

Never reuse a code between test runs. Reset the local authorization server database so each case starts fresh.

### 11.22 Final note

A passing negative suite is evidence, not a guarantee. Combine it with code review of the validation logic for the strongest assurance.

## Summary

OAuth flow testing exercises each validation point with negative cases on a local deployment. Confirm exact redirect matching, state and PKCE checks, single-use codes, client authentication, scope allowlists, and token audience enforcement.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF, October 2012. Accessed 2026-11-26.
- [RFC 7636: Proof Key for Code Exchange](https://www.rfc-editor.org/rfc/rfc7636) — IETF, September 2015. Accessed 2026-11-26.
- [RFC 6819: OAuth 2.0 Threat Model](https://www.rfc-editor.org/rfc/rfc6819) — IETF, January 2013. Accessed 2026-11-26.
- [OWASP OAuth 2.0 Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth_2.0_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
