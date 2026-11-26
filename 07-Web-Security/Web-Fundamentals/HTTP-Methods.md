---
title: HTTP Methods
aliases:
  - HTTP Verbs
  - Request Methods
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP Methods

> [!info]+ Key idea
>
> An HTTP method describes the action a client wants the server to perform on a resource. Methods such as GET and POST have precise meanings, and properties such as safe and idempotent determine caching and retry behavior. Security flaws appear when applications ignore those meanings or when dangerous methods are left enabled on endpoints.

## What HTTP Methods Are

The request method, sometimes called an HTTP verb, is the first token in an HTTP request line. It tells the server what the client intends. For example, `GET /profile` asks to retrieve a representation of the profile resource. `POST /orders` asks to submit data that creates or processes something. Methods are defined in RFC 9110. See [[HTTP-Request-Structure]].

> [!note]+ Resource versus representation
>
> A resource is the abstract thing identified by a URL, such as a user account. A representation is a concrete form of that resource, such as an HTML page or a JSON document. GET retrieves a representation, not the resource itself.

## Core Methods

| Method | Intended action | Safe | Idempotent | Typically cacheable |
|---|---|---|---|---|
| GET | Retrieve a representation | Yes | Yes | Yes |
| HEAD | Retrieve headers only | Yes | Yes | Yes |
| POST | Submit data for processing | No | No | Only with explicit freshness |
| PUT | Replace a resource with the request content | No | Yes | No |
| PATCH | Apply a partial change | No | No | No |
| DELETE | Remove a resource | No | Yes | No |
| OPTIONS | Describe communication options | Yes | Yes | No |
| TRACE | Echo the request for diagnosis | Yes | Yes | No |
| CONNECT | Establish a tunnel to another server | No | No | No |

Safe means the method is not expected to change server state. Idempotent means repeating the same request has the same effect as making it once. These properties are promises made by the client and expectations set by the specification. A server can violate them, but doing so breaks caches and automated clients.

### GET and HEAD

GET is the most common method. It requests a representation of a resource. GET requests should have no side effects beyond logging and measurement. HEAD is identical to GET except that the server sends only headers and no body. Browsers and crawlers use HEAD to check whether a page changed or whether a link works. See [[HTTP-Response-Structure]].

### POST

POST submits data for processing. The result depends on the application. It may create a resource, update several resources, or trigger an action. POST is neither safe nor idempotent, so retrying it can duplicate effects. Applications use unique request tokens to prevent duplicate submissions.

### PUT and PATCH

PUT replaces the entire resource at the target with the request body. If the resource does not exist, the server may create it. Repeating the same PUT has the same result, which makes PUT idempotent. PATCH applies a partial modification described in the body. Formats such as JSON Patch define precise operations. PATCH is not guaranteed idempotent because some patch operations depend on current state.

### DELETE and OPTIONS

DELETE requests removal of a resource. It is idempotent: deleting an already deleted resource should not produce a different lasting effect. OPTIONS returns information about the methods and features supported for a target. Browsers use OPTIONS for Cross-Origin Resource Sharing (CORS) preflight requests. See [[CORS-Overview]].

### TRACE and CONNECT

TRACE asks the server to echo the request back. It was designed for diagnosis. Because it can reflect headers, it was used in cross-site tracing attacks where script read sensitive headers. Most servers disable it. CONNECT asks a proxy to establish a tunnel to a target host and port, typically for HTTPS. See [[Forward-Proxies]].

```mermaid
flowchart TD
    A["Client needs an action"] --> B{"Retrieve data?"}
    B -->|Yes| C["Use GET or HEAD"]
    B -->|No| D{"Replace whole resource?"}
    D -->|Yes| E["Use PUT"]
    D -->|No| F{"Partial change?"}
    F -->|Yes| G["Use PATCH"]
    F -->|No| H{"Remove resource?"}
    H -->|Yes| I["Use DELETE"]
    H -->|No| J["Use POST for processing"]
```

## Security Analysis

Method handling is a frequent source of security bugs.

Threats and root causes:

- State-changing GET. If an application performs an action through a GET request, a simple image tag or link can trigger it. This enables cross-site request forgery (CSRF) because browsers send GET requests automatically for many resources.
- Verb tampering. An access control rule may allow only GET to a path, while the underlying handler also accepts POST or PUT. If the rule checks the method incorrectly, an attacker can use a different verb to bypass it.
- Method override. Some frameworks accept a header such as `X-HTTP-Method-Override` or a form field named `_method` to change the effective method. If a proxy checks the real method but the application honors the override, controls diverge.
- Unsafe methods enabled. PUT and DELETE may be enabled on a server without authentication, allowing file or resource modification.
- TRACE reflection. If TRACE is enabled, script from another origin may read headers that are otherwise hidden, including authentication data in older designs.
- CONNECT abuse. A permissive proxy can be used to reach internal services or arbitrary ports. See [[Forward-Proxies]].
- OPTIONS disclosure. A verbose OPTIONS response may list internal methods or framework versions.
- CSRF through POST. POST is not automatically safe. Without a token, SameSite cookie policy, or origin check, an attacker can submit a cross-site form. See [[Cookies-and-Sessions-HTTP]].

Prerequisites for verb tampering are modest: the attacker needs to send a different method. Method override abuse needs a framework that honors the header. TRACE abuse needs an old browser behavior or a misconfigured client.

Impact includes unauthorized state changes, access control bypass, and information disclosure.

Detection includes testing each method against each route, checking that access control is independent of method spelling, and reviewing proxy and application method policies for agreement.

Prevention and mitigation:

- Keep GET and HEAD free of side effects.
- Use POST, PUT, PATCH, or DELETE for state changes, with CSRF protection where cookies authenticate the user.
- Enforce authorization on the server for every method on every route.
- Disable TRACE and any unused methods.
- Reject method override headers at the edge, or ensure the edge and application use the same effective method.
- Restrict CONNECT to approved destinations and ports.
- Return minimal information from OPTIONS.
- Test method handling in automated security tests.

> [!important]+ A method name is not an access control
>
> Denying GET on a path does not protect POST on the same path. Apply authorization to the resource and action, not only to the verb.

Limitations include legacy clients that cannot send PUT or DELETE, which is why method override exists. If you must support it, handle it in one place and make every layer agree.

## Practical Examples

These examples use a local server and lab data.

### Example 1: Trying methods with curl

```bash
for m in GET HEAD POST PUT PATCH DELETE OPTIONS TRACE; do
  printf '%s ' "$m"
  curl -s -o /dev/null -w '%{http_code}\n' -X "$m" http://127.0.0.1:8000/resource/1
done
```

Purpose: the loop sends each method to a local resource and prints the status code. This reveals which methods the server accepts.

Prerequisites: curl and a local server on port 8000.

Expected output is illustrative: `GET 200`, `HEAD 200`, `POST 405`, `PUT 405`, and so on. Your values will differ.

Security implications: a method that returns something other than 405 may be handled. Confirm that each is authorized.

Common errors: a 405 means the method is not allowed, which is the desired result for unused methods.

Verification: compare results before and after hardening the server configuration.

### Example 2: Exercising methods with Python requests

```python
import requests

base = "http://127.0.0.1:8000/resource/1"
methods = ["get", "post", "put", "patch", "delete", "options"]

for method in methods:
    r = getattr(requests, method)(base, timeout=5)
    print(method.upper(), r.status_code)
```

Purpose: `getattr` selects the requests function for each method name. The script prints the status for each call.

Prerequisites: Python 3.11, requests, and a local server.

Expected output is illustrative: `GET 200`, `POST 405`, `PUT 405`, and similar.

Security implications: automated method checks belong in a test suite. A newly added route should not silently accept unsafe methods.

Common errors: a `ConnectionError` means the server is not running.

Verification: compare the results with the curl loop.

### Example 3: Safe and unsafe state changes

```python
from flask import Flask, request

app = Flask(__name__)

@app.get("/count-unsafe")
def count_unsafe():
    with open("lab-count.txt", "a", encoding="utf-8") as f:
        f.write("visited\n")
    return {"ok": True}

@app.post("/count-safe")
def count_safe():
    token = request.headers.get("X-Lab-Token", "")
    if token != "expected-lab-token":
        return {"error": "forbidden"}, 403
    with open("lab-count.txt", "a", encoding="utf-8") as f:
        f.write("visited\n")
    return {"ok": True}
```

Purpose: the first route changes state on GET, which violates the safe property and enables CSRF. The second requires POST and a token, which makes a cross-site request much harder.

Prerequisites: Flask and a writable local file.

Expected output is illustrative: the unsafe route writes on every visit; the safe route writes only with the correct token.

Security implications: GET should be reserved for reads. Use a token or other CSRF defense for state changes authenticated by cookies.

Common errors: using a predictable token defeats the control. Use a random per-session value in real applications.

Verification: call both routes from a simple local HTML page and confirm only the safe route resists an unsolicited request.

## Advanced Topics

RESTful design maps resources and methods together. A collection may support GET to list and POST to create. An item may support GET, PUT, PATCH, and DELETE. This convention makes behavior predictable and helps security review, because each route has an expected set of verbs.

WebDAV extends HTTP with methods such as PROPFIND, MKCOL, and LOCK for distributed authoring. These methods are powerful and should be enabled only when required and with strict authentication.

Idempotency keys are a practical defense for retries. A client sends a unique key with a POST request, and the server records which keys it has processed. A repeated request with the same key returns the original result instead of performing the action again. This protects payment and ordering flows.

Trade-offs include client compatibility. Some networks and libraries block uncommon methods. Design APIs with the methods you can actually support and document them clearly.

## Common Misconceptions

- Misconception: GET has no body. Correction: HTTP does not forbid a body, but it has no defined meaning and many implementations ignore it.
- Misconception: POST always creates a resource. Correction: POST semantics are defined by the target resource.
- Misconception: PUT and POST are interchangeable. Correction: PUT is idempotent replacement; POST is processing.
- Misconception: disabling TRACE is enough to stop header reflection. Correction: reflection can occur in application code and error pages too.

## Worked Scenario: Auditing Method Handling on an API

A reviewer tests a lab API that exposes `/users/{id}`. The expected behavior is GET to read, PUT to replace, PATCH to modify partially, and DELETE to remove. The reviewer begins by sending OPTIONS to the collection and reads the Allow header to see what the framework advertises.

The first finding is that OPTIONS returns a long list including TRACE and CONNECT. The reviewer sends TRACE with a custom header and sees the header echoed. TRACE is disabled in configuration. CONNECT is rejected at the application layer because it is a proxy method, not an application method.

The second finding is a verb mismatch. An access control rule denies POST to `/users/admin` at the proxy. The reviewer sends PUT to the same path and receives 200. The rule was written for one method, while the handler accepts several. The team replaces method-specific deny rules with a resource-level authorization check that runs in the application regardless of verb.

The third finding is method override. The framework honors a form field named `_method`. A request sent as POST with `_method=DELETE` reaches a delete handler, while the proxy logged POST. The team disables the override feature because no client needs it. If it were required, the proxy would have to apply the same override before logging and authorizing.

The fourth finding is a state-changing GET. The endpoint `/users/{id}/logout` performs a state change when fetched. The reviewer marks this as a CSRF risk because an image tag could trigger it. The team changes it to POST with a CSRF token and keeps a redirect to a confirmation page after success.

The fifth finding is idempotency. A client retries a POST that creates an order, and two orders appear. The team adds an idempotency key header so repeated requests with the same key return the original result.

The reviewer writes each finding as a test: TRACE rejected, PUT authorized, override ignored, logout requires POST, and duplicate keys produce one order. These tests run on every build. The scenario shows that method handling is not a single configuration setting. It spans server configuration, proxy policy, framework behavior, and application design.

## Methods in Automated Security Testing

Automated scanners and fuzzers rely on method behavior to find flaws. A test that only sends GET requests will miss handlers reachable through PUT, PATCH, or DELETE. A test that assumes method names are spelled correctly will miss override mechanisms. A practical method test matrix covers each route with each supported verb and compares the status codes.

The matrix should also compare response bodies. A route that returns 403 for one user and 404 for another reveals permission information, regardless of the method. A route that accepts an unexpected verb and returns 200 may have an authorization rule that only names one method. A route that accepts TRACE and echoes headers is misconfigured.

For state-changing methods, tests must be repeatable. Use a dedicated lab account and reset its data between runs. Sending DELETE to a production-like endpoint during a test can destroy real records. This is why the vault requires labs on localhost, containers, or authorized environments. A test harness should refuse to run against a host that is not on an allowlist.

Method semantics also guide API design reviews. If a client retries a POST after a timeout and creates duplicate orders, the fix is an idempotency key, not a change to GET. If a client needs to update one field, PATCH is more accurate than PUT, but the patch format must be validated. If a logout action is exposed as GET, it should become POST with a token. Each of these decisions reduces a class of bugs.

Finally, document the effective method of every endpoint in the API inventory. Include methods accepted through overrides. An inventory that lists only the intended method will not match what an attacker can reach. Reviewers should compare the inventory with observed behavior from the test matrix, and differences should be resolved before release.

## Summary

HTTP methods express intent: GET and HEAD retrieve, POST processes, PUT replaces, PATCH modifies partially, DELETE removes, OPTIONS describes, TRACE echoes, and CONNECT tunnels. Safe and idempotent properties guide caching and retries. Security requires side-effect-free GET, authorization for every method, disabled TRACE and unused methods, and agreement between proxy and application about overrides. The next note examines the full structure of an HTTP request.

## References

- [HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — R. Fielding et al., RFC 9110 — RFC Editor. Accessed 2026-11-26.
- [Hypertext Transfer Protocol — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — R. Fielding et al., RFC 9112 — RFC Editor. Accessed 2026-11-26.
- [RFC 5789: PATCH Method for HTTP](https://www.rfc-editor.org/rfc/rfc5789) — L. Dusseault and J. Snell, RFC 5789 — RFC Editor. Accessed 2026-11-26.
- [MDN Web Docs: HTTP request methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods) — Mozilla. Accessed 2026-11-26.
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
- [Requests documentation](https://requests.readthedocs.io/en/latest/) — Kenneth Reitz and contributors. Accessed 2026-11-26.
