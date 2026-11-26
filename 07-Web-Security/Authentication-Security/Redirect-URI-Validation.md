---
title: Redirect URI Validation
aliases:
  - OAuth Redirect URI Security
  - Redirect URI Allowlist
tags:
  - web-security
  - authentication
  - oauth
  - redirect
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Redirect URI Validation

> [!info]+ Key idea
>
> A redirect URI tells the authorization server where to send the browser with an authorization code. If validation is loose, an attacker can receive that code. Exact registration and exact comparison of the URI are therefore essential OAuth controls.

## 1. Fundamentals

### 1.1 What a redirect URI does

In the Authorization Code flow, the client includes a redirect URI in its authorization request. After the user approves, the authorization server sends the browser to that URI with a `code` parameter. The client's handler at that URI receives the code and exchanges it for tokens.

The redirect URI is a trust decision. By sending the code there, the authorization server asserts that only the legitimate client controls that location. If the assertion is wrong, the code goes to an attacker.

### 1.2 The threat in one sentence

An attacker who can make the authorization server send the code to a URI they control can redeem that code, especially when the client is public or PKCE is missing.

### 1.3 Simple example

A legitimate client registers `http://127.0.0.1:8000/callback`. An attacker sends a request with `redirect_uri=http://evil.localhost/callback`. If the server blindly trusts the parameter, it sends the code to the attacker's host. The attacker then redeems it. Correct validation rejects the request because the URI is not registered.

### 1.4 Terminology

- Registered redirect URI: a URI the client owner registered with the authorization server in advance.
- Exact match: a comparison that requires every character of scheme, host, port, path, and query to be identical.
- Open redirect: a legitimate site endpoint that forwards users to an arbitrary URL supplied in a parameter.
- Loopback redirect: a redirect to `127.0.0.1` used by native apps, described in RFC 8252.

## 2. Architecture and Technical Internals

### 2.1 Where validation happens

Validation occurs at two points.

1. At the authorization endpoint, before the user is asked to approve. The server must confirm that the supplied redirect URI is registered for the client.
2. At the token endpoint, when the code is redeemed. The server must confirm that the redirect URI supplied with the token request matches the one used in the authorization request and is registered.

Checking only one point is not enough. The first check protects the user session; the second binds the code to its original destination.

### 2.2 Registration model

RFC 6749 requires the authorization server to obtain the client's redirect URI during registration. It recommends an exact match. RFC 6749 allows more relaxed matching only with caution, and current best practice rejects wildcards and pattern matching.

| Model | Security | Comment |
|---|---|---|
| Exact string match | Strong | Recommended |
| Prefix or wildcard match | Weak | Can be abused with path confusion |
| No registration | Broken | Allows arbitrary code delivery |
| Dynamic registration | Acceptable if controlled | RFC 7591 with validation |

### 2.3 Parsing and comparison rules

A robust comparison follows these steps.

1. Parse both URIs into components with a standards-compliant parser.
2. Compare the scheme, requiring exact case-insensitive scheme equality as appropriate.
3. Compare the host exactly, including case rules.
4. Compare the port explicitly, treating an absent port as the scheme default.
5. Compare the path exactly, with no normalization that changes meaning.
6. Compare the query string exactly if queries are registered.
7. Reject fragments, because fragments are not sent to the server and create ambiguity.

The simplest safe approach is to compare the entire URI string byte for byte against a registered set, without parsing. This avoids parser differential bugs. RFC 3986 defines URI syntax, and differences between parsers have caused real vulnerabilities.

### 2.4 Request and redirect examples

Authorization request with a registered redirect URI:

```http
GET /authorize?response_type=code&
client_id=calendar-app&
redirect_uri=http%3A%2F%2F127.0.0.1%3A8000%2Fcallback&
scope=read%3Aevents&
state=random-state&
code_challenge=EXAMPLE-CHALLENGE&
code_challenge_method=S256 HTTP/1.1
Host: auth.localhost
```

Response after approval:

```http
HTTP/1.1 302 Found
Location: http://127.0.0.1:8000/callback?code=EXAMPLE-CODE&state=random-state
```

If the registered URI had been `http://127.0.0.1:8000/` but the request used `/callback`, a loose prefix match would accept it. An exact match rejects it.

### 2.5 The open redirect connection

If a registered redirect URI points to an endpoint that forwards to arbitrary locations, the code can be forwarded. For example, a client registers `http://127.0.0.1:8000/go?next=`. If that endpoint redirects to the value of `next`, an attacker can set `next` to their own server. The code then travels with the redirect. Clients must never combine open redirect behavior with an OAuth callback. See `Common-Vulnerabilities/Open-Redirects.md` in this vault.

## 3. Security Analysis

### 3.1 Code interception via unregistered URI

Root cause: the server trusts a caller-supplied URI. Prerequisite: the attacker can craft an authorization request and lure a user. Mechanism: the code is delivered to the attacker's URI. Impact: token theft and account access. Mitigation: exact registration match at both endpoints.

### 3.2 Wildcard abuse

A server that allows `http://127.0.0.1:8000/*` may accept `http://127.0.0.1:8000/../../evil` or a subdomain that the attacker controls, depending on the matching logic. The fix is to remove wildcards. RFC 8252 notes that native apps may use loopback redirects with a dynamic port, but the host must remain `127.0.0.1` and the port must be validated carefully.

### 3.3 Parser differential

Two systems may parse the same URI differently. A reverse proxy may see one host while the application sees another. An attacker can exploit this to pass validation but reach a different destination. Mitigation: use one parser, normalize once, and prefer exact string comparison against a small registered set.

### 3.4 Token endpoint mismatch

If the token endpoint does not check the redirect URI, an attacker who somehow obtains a code can redeem it with a different URI. RFC 6749 requires the server to ensure that the redirect URI in the token request matches the one in the authorization request.

### 3.5 Detection

Log every authorization request with its client ID and redirect URI. Alert on requests with unregistered URIs, on near-miss URIs that differ by one character, and on token requests where the redirect URI differs from the one stored with the code. These are strong attack signals.

### 3.6 Limitations

Exact matching requires discipline when a client needs multiple environments. Development, staging, and production need separate registrations. This is a feature, not a bug, because it prevents a development endpoint from receiving production codes.

## 4. Practical Implementation

### 4.1 Exact matching function

```python
def is_registered(redirect_uri, registered):
    return redirect_uri in registered
```

Explanation: the function uses exact string membership in a set. There is no parsing or normalization. The dependency is the Python standard library. Expected output is a boolean. This is the safest form of comparison for a small registered set. A common error is to use `startswith`, which allows `http://127.0.0.1:8000/callback/evil` to pass.

### 4.2 Vulnerable and corrected checks

Here is a vulnerable check using a prefix comparison.

```python
# Vulnerable: prefix match lets an attacker append a path.
def vulnerable_check(uri):
    return uri.startswith("http://127.0.0.1:8000/callback")
```

Here is the corrected check with exact matching.

```python
# Corrected: only a previously registered URI is accepted.
REGISTERED = {"http://127.0.0.1:8000/callback"}

def safe_check(uri):
    return uri in REGISTERED
```

The vulnerable check accepts `http://127.0.0.1:8000/callback.evil.localhost` if the string is crafted to begin with the allowed prefix, depending on how it is assembled, and it accepts appended paths. The corrected check accepts exactly one string.

### 4.3 Validating at the token endpoint

```python
def validate_token_redirect(stored_redirect, submitted_redirect, registered):
    if submitted_redirect != stored_redirect:
        return False
    return submitted_redirect in registered
```

Explanation: the function first requires the submitted URI to match the one stored with the code, then requires it to be registered. Both checks matter. Expected output is a boolean. A common error is to compare only against registration but not against the code's original URI.

### 4.4 Lab verification checklist

1. Confirm an unregistered redirect URI is rejected at the authorization endpoint.
2. Confirm a URI that differs by a trailing slash is rejected.
3. Confirm a URI with a different port is rejected.
4. Confirm a token request with a mismatched redirect URI is rejected.
5. Confirm a registered open redirect endpoint cannot forward the code.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Native app loopback redirects

RFC 8252 recommends that native apps register a loopback redirect using `127.0.0.1` or `[::1]` with a dynamic port. The authorization server must allow the port to vary while keeping the host and path fixed. This is one legitimate case of limited flexibility. The server should still enforce that the host is exactly the loopback address and the path matches exactly.

### 5.2 Custom URL schemes

Mobile apps may use custom URL schemes. RFC 8252 warns that a malicious app can register the same scheme, so proof of possession through PKCE is essential. Claimed HTTPS redirects are preferred where available because they tie the redirect to a domain the app controls.

### 5.3 Multi-environment registrations

Enterprises should maintain separate client registrations per environment, each with its own redirect URIs and credentials. Automation can generate registrations from infrastructure code, but the exactmatch rule must remain.

### 5.4 Standards direction

Current best practice strongly prefers exact string matching and disallows wildcards. The OAuth 2.0 Security Best Current Practice document warns against open redirects on the client and recommends that authorization servers reject them. Readers should check the latest guidance because this area has evolved significantly since RFC 6749.

## 6. Worked Examples and Deeper Analysis

### 6.1 Why this control has such high value

Redirect URI validation is inexpensive to implement and prevents a severe class of attacks. An authorization code is a short-lived credential that can be redeemed for tokens. Any weakness in deciding where the code goes hands that credential to an attacker. Because the check is a simple string comparison, there is no excuse for omitting it.

RFC 6749 requires the authorization server to confirm that the redirect URI matches one registered by the client. The original text allowed some flexibility, but years of incidents showed that flexibility was dangerous. Current best practice requires exact matching. A reader studying older implementations may see pattern matching and should treat it as a defect.

### 6.2 A catalogue of bypass patterns

Attackers have tried many variations. Understanding them shows why exact matching is necessary.

- Adding a path segment: registered `/callback`, request `/callback/admin`.
- Changing the host case in a parser that treats it differently from the validator.
- Adding a port when the registered URI uses the default port.
- Using a host that is a suffix of the registered host, such as `localhost.evil.localhost`.
- Adding a fragment, which the server ignores but a browser may interpret differently.
- Adding an encoded character that one parser decodes and another does not.
- Using an open redirect on the registered domain to forward the code.
- Registering a URI with a wildcard and then supplying a subdomain the attacker controls.

Exact string comparison against a small set defeats all of these. Parsing and normalizing increases the chance of a differential bug.

### 6.3 Case study: wildcard subdomain

A provider registers `http://*.example.local/callback` for a client. An attacker controls `evil.example.local` and supplies it as the redirect URI. The wildcard match succeeds. The provider sends the code to the attacker's host. The fix is to register `http://app.example.local/callback` exactly. Wildcards turn a bounded permission into an open-ended one.

### 6.4 Case study: parser differential

A front proxy normalizes URI paths before forwarding a request to the application. The application performs its own validation on the original string. An attacker crafts a URI containing encoded dot segments. The proxy sees one destination and the application sees another. The code reaches an unintended endpoint. The fix is to validate once, in one component, with one parser, and to compare the exact string against the registered set.

### 6.5 Loopback redirects in native applications

RFC 8252 allows native applications to register a loopback redirect with a dynamic port. This is a controlled exception to exact matching. The server must still enforce that the host is exactly `127.0.0.1` or the IPv6 loopback address and that the path matches exactly. It should allow only ports in a reasonable range and should not allow any other host. A naive implementation that permits any localhost-style name can be exploited.

### 6.6 Relationship to PostMessage and browser apps

Browser applications sometimes receive the authorization response through a `postMessage` listener rather than a redirect. The same correlation principles apply. The client must validate the origin of the message with exact equality and must check state. Accepting a message from any origin is equivalent to accepting any redirect URI. See `06-Browser-Security/` in this vault for the Same-Origin Policy and message handling details.

### 6.7 Testing redirect validation locally

1. Register exactly one redirect URI on a local provider: `http://127.0.0.1:8000/callback`.
2. Confirm that URI is accepted.
3. Try `/callback/` with a trailing slash and confirm rejection.
4. Try a different port and confirm rejection.
5. Try a different host and confirm rejection.
6. Try a URI with an added fragment and confirm rejection.
7. Configure an open redirect on the client and confirm the code can be forwarded if the registered URI points to it.
8. Replace the open redirect with a dedicated callback endpoint and confirm forwarding is impossible.

Record only observed behavior. If a test cannot be completed, mark it as untested.

### 6.8 Logging and alerting

Log every authorization request with client ID and redirect URI. Build alerts for the following signals.

- A redirect URI not in the client's registered set.
- A URI that differs from a registered URI by one character.
- Repeated rejections from one client, which may indicate an attacker probing.
- A token request whose redirect URI differs from the one stored with the code.

These signals are high value because legitimate clients rarely produce them. A near miss is especially suspicious and often indicates an active attack.

### 6.9 Common implementation errors

- Using `startswith` or a regular expression instead of exact comparison.
- Normalizing the URI before comparison in a way that changes meaning.
- Checking registration only at the authorization endpoint.
- Allowing a fragment in the redirect URI.
- Registering a wildcard for convenience.
- Using a callback endpoint that forwards to arbitrary locations.

Each error maps to a test in the local lab. A small negative suite should cover all of them.

## 7. Additional Considerations

### 7.1 Redirect URIs and response modes

The same redirect URI can be used with different response modes. A code response appends query parameters. A fragment response appends after a hash. A form-post response sends parameters in the body. A client should register a redirect URI for each response mode it uses, or at least confirm that the server treats them consistently. A server that validates the base URI but ignores the response mode may allow a code to be delivered in a location the client does not expect.

### 7.2 Port dynamics in development

Developers often run clients on random ports during local development. It is tempting to register a wildcard port. Avoid this habit. Register the specific ports you use, even if that means several entries. A fixed set of registered URIs is auditable; a wildcard is not. If a framework assigns a new port on every run, configure it to use a fixed port for OAuth testing.

### 7.3 Relationship to CORS

A browser-based client that exchanges a code directly from JavaScript must call the token endpoint cross-origin. That requires CORS support at the token endpoint. This is one reason confidential clients and Backend for Frontend patterns are preferred: they avoid exposing the token endpoint to browser scripts and the associated CORS complexity. Cross-origin token requests also broaden the places where a token might be observed. See `06-Browser-Security/` in this vault for CORS behavior.

### 7.4 Immutable registration records

Treat redirect URI registrations as security-sensitive configuration. Require review before adding or changing one. Record who made the change and why. An attacker who gains access to the client registration portal could add a redirect URI they control and then steal codes. Protect that portal with strong authentication and audit logging.

### 7.5 Summary of validation points

A final checklist consolidates the guidance.

1. Register full URIs with scheme, host, port, and path.
2. Do not use wildcards or pattern matching.
3. Compare exactly at the authorization endpoint.
4. Compare exactly at the token endpoint against both the registration and the code's stored value.
5. Reject fragments.
6. Ensure the registered endpoint does not forward arbitrary URLs.
7. Treat loopback ports as a controlled exception with fixed host and path.
8. Log and alert on near misses.
9. Protect the registration portal.
10. Test all negative cases in a local lab.

When in doubt, reject. A false rejection is visible and fixable; a false acceptance can leak a code silently. Exact matching makes this decision simple and removes the need for complex normalization logic.

## Summary

Redirect URI validation prevents authorization codes from reaching the wrong party. Register exact URIs, compare them exactly at both the authorization and token endpoints, reject wildcards, avoid open redirects on the client, and log near misses. Exact matching is simple, cheap, and one of the highest value OAuth controls.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework, Section 3.1.2](https://www.rfc-editor.org/rfc/rfc6749#section-3.1.2) — IETF, October 2012. Accessed 2026-11-26.
- [RFC 6749: The OAuth 2.0 Authorization Framework, Section 10.15](https://www.rfc-editor.org/rfc/rfc6749#section-10.15) — IETF, October 2012. Accessed 2026-11-26.
- [RFC 8252: OAuth 2.0 for Native Apps](https://www.rfc-editor.org/rfc/rfc8252) — IETF, October 2017. Accessed 2026-11-26.
- [RFC 3986: Uniform Resource Identifier Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986) — IETF, January 2005. Accessed 2026-11-26.
- [RFC 6819: OAuth 2.0 Threat Model and Security Considerations](https://www.rfc-editor.org/rfc/rfc6819) — IETF, January 2013. Accessed 2026-11-26.
- [OAuth 2.0 Security Best Current Practice draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-security-topics/) — IETF OAuth Working Group. Accessed 2026-11-26.
- [OWASP OAuth 2.0 Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth_2.0_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
