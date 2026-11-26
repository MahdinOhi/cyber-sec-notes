---
title: URL Parsing in SSRF
aliases:
  - URL Parsing SSRF
  - URL Parser Differentials
tags:
  - web-security
  - ssrf
  - parsing
  - vulnerability
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# URL Parsing in SSRF

> [!info]+ Key idea
>
> URL parsing turns a string into structured parts such as scheme, host, and port. Different libraries can parse the same string differently. An SSRF defense that relies on one parser can be bypassed when another component interprets the input in a different way. The fix is to validate the parsed structure and connect using that same validated structure.

## 1. Fundamentals

### Definition

A Uniform Resource Locator (URL) is a compact string that identifies a resource and how to retrieve it. Parsing is the process of splitting that string into components. The generic syntax is defined in RFC 3986. The main components are scheme, authority, path, query, and fragment.

The authority contains user information, a host, and a port. The host may be a domain name, an IPv4 address, or an IPv6 address in brackets. Confusion about which part is the real host is a common source of SSRF.

### URL components

A full example is:

```text
https://user:pass@example.local:8443/path/item?q=1#section
```

The parts are:

- Scheme: `https`
- User information: `user:pass`
- Host: `example.local`
- Port: `8443`
- Path: `/path/item`
- Query: `q=1`
- Fragment: `section`

Only the scheme, host, and port determine where a connection goes. A naive validation that searches the whole string for the host name can be fooled by text in the user information or path.

### Why parsing matters for SSRF

Applications often validate a URL by checking whether it starts with an approved prefix or contains an approved hostname. That approach inspects the raw string, not the parsed structure. Because URLs have multiple valid encodings and confusing authority forms, raw string checks are unreliable.

The second problem is parser differential. A parser differential is a mismatch between two components that parse the same input. A validator may use one library and the HTTP client may use another. If they disagree about the host, the validator approves one destination and the client connects to another.

### Simple illustrative example

Suppose a validator checks that the string begins with `https://allowed.example.local/`. A string that begins with that text but places the real host after an `@` sign can be parsed with a different host by the HTTP client. The prefix check passes, but the connection goes elsewhere. This is a concept demonstration; no payload is provided against a real system.

### Importance

URL parsing is the first line of SSRF defense. If parsing is wrong, every later check operates on the wrong value. Understanding parsing is therefore a prerequisite for [[IP-Address-Validation]] and [[SSRF-Prevention-and-Detection]].

## 2. Technical internals

### Parsing models

Two major models exist.

- RFC 3986 is the generic standard used by many libraries such as Python `urllib.parse`.
- WHATWG URL Standard is the browser-oriented standard used by JavaScript runtimes and browsers. It normalizes input more aggressively.

These models differ in how they treat backslashes, dots, encoded characters, and unusual hosts. An application that validates with one model and connects with another creates a gap.

### The authority trap

The authority component can contain user information separated by `@`. A parser must take the text after the last `@` as the host. A naive parser that takes the text after the first `@` may choose the wrong host. Encoded `@` characters and backslashes add more confusion.

### Encoded characters

Percent encoding represents a byte as a percent sign followed by two hexadecimal digits. Some parsers decode percent-encoded characters before identifying the host. Others do not. If a validator sees an encoded dot and the client decodes it into a real dot, the two interpretations of the address differ.

### Dot segments and normalization

Path segments `.` and `..` have special meaning. RFC 3986 defines a removal algorithm that resolves them. A URL may contain encoded forms such as `%2e%2e`. Different libraries normalize these at different stages. Normalization can change the effective path after validation.

### Scheme handling

The scheme decides which handler processes the URL. A client may support `file`, `ftp`, or custom schemes in addition to HTTP. An allowlist must name allowed schemes explicitly. A check that only looks for the presence of the substring `http` can be satisfied by ahost such as `http.evil.example.local`.

### Parsing and connection flow

```mermaid
flowchart TD
  A["Raw URL string"] --> B["Validator parser produces host one"]
  B --> C{"Is host one allowed?"}
  C -->|Yes| D["Request sent to HTTP client"]
  C -->|No| E["Reject request"]
  D --> F["Client parser produces host two"]
  F --> G["DNS resolves host two"]
  G --> H["Socket connects to resolved address"]
```

The diagram shows the gap. Host one is checked. Host two is connected. A safe design removes the gap by passing the validated structured object into the client and by making the client use the same interpretation.

### Comparison of parser behavior

| Parser | Model | Notable behavior |
|---|---|---|
| Python `urllib.parse.urlsplit` | RFC 3986 style | Does not decode percent escapes in host by default |
| Python `requests` | Uses urllib3 and its own parsing | Follows redirects and normalizes some inputs |
| Node.js `URL` | WHATWG | Normalizes dots and backslashes aggressively |
| Browser `fetch` | WHATWG | Applies full browser URL normalization |

The table is a high-level summary. Exact behavior depends on library version and should be checked against official documentation before relying on it.

## 3. Security analysis

### Threat model

The attacker controls a URL string. The attacker can choose unusual but syntactically valid forms. The validator and the client may disagree. The attacker exploits that disagreement to make the client connect to a destination that the validator would have rejected.

### Attack surface

- Any endpoint that accepts a URL.
- Any code that checks a URL with string operations such as prefix, suffix, or substring checks.
- Any code that validates with a different library than it connects with.
- Redirect handling, which creates a second parsing event.

### Root cause

The root cause is validating a textual representation instead of the semantic destination, combined with inconsistent parsers across components.

### Affected components

- Validator functions.
- URL parsing libraries.
- HTTP clients.
- Redirect handlers.
- DNS resolution.

### Prerequisites

1. A user-controlled URL reaches both a validator and a client.
2. The validator uses a weaker or different parser than the client.
3. The client performs the connection after validation.

### Mechanism

The attacker crafts a URL that is accepted by the validator but interpreted differently by the client. The acceptance is based on string form. The connection is based on parsed structure. The mismatch is the vulnerability.

### Impact

- Bypass of host allowlists.
- Connection to internal or loopback addresses.
- Access to metadata endpoints.
- Defeat of logging that records only the pre-parse string.

### Detection

Review code for string-based URL checks such as `startswith`, `endswith`, or `in` on a URL value. Check whether the same parsed object is passed to the client. Add tests that supply equivalent URLs in different encodings and assert consistent results.

### Limitations

A robust parser does not solve every problem. DNS rebinding and redirects still require separate controls. Parser hardening removes one bypass class, not the whole vulnerability.

## 4. Practical implementation

### Vulnerable string-prefix check in Django

```python
# Lab only. Do not deploy.
from django.http import HttpResponse
import requests

PREFIX = "https://allowed.example.local/"

def preview(request):
    url = request.GET.get("url", "")
    if url.startswith(PREFIX):
        data = requests.get(url, timeout=3)
        return HttpResponse(data.text)
    return HttpResponse("Rejected", status=400)
```

The check inspects only the beginning of the string. It does not confirm that the parsed host is the approved host, and it does not disable redirects.

Dependencies: Python 3.11, Django, `requests`. Install in a lab virtual environment.

### Corrected structural check in Django

```python
# Lab-safe pattern.
from urllib.parse import urlsplit
from django.http import HttpResponse, HttpResponseBadRequest
import requests

ALLOWED_HOSTS = {"allowed.example.local"}

def preview_safe(request):
    raw = request.GET.get("url", "")
    try:
        parts = urlsplit(raw)
    except ValueError:
        return HttpResponseBadRequest("Invalid URL")
    if parts.scheme != "https":
        return HttpResponseBadRequest("Scheme not allowed")
    if parts.username is not None or parts.password is not None:
        return HttpResponseBadRequest("User information not allowed")
    host = parts.hostname
    if host is None or host.lower() not in ALLOWED_HOSTS:
        return HttpResponseBadRequest("Host not allowed")
    if parts.port not in (None, 443):
        return HttpResponseBadRequest("Port not allowed")
    # Reconstruct a canonical URL from validated parts only.
    safe_url = f"https://{host}/" + parts.path.lstrip("/")
    data = requests.get(safe_url, allow_redirects=False, timeout=3)
    return HttpResponse(data.text)
```

The corrected view parses once, checks scheme, user information, host, and port, then reconstructs a fresh URL from the validated parts. Reconstructing the URL prevents hidden characters in the original string from reaching the client. Redirects are disabled.

### Vulnerable Express.js example

```javascript
// Lab only. Do not deploy.
app.get("/preview", async (req, res) => {
  const url = req.query.url;
  if (url.includes("allowed.example.local")) {
    const data = await fetch(url);
    res.send(await data.text());
  } else {
    res.status(400).send("Rejected");
  }
});
```

The substring check can be satisfied by text that is not the host. The WHATWG parser used by Node.js may choose a different host.

### Corrected Express.js example

```javascript
// Lab-safe alternative using a single parsed object.
const ALLOWED_HOSTS = new Set(["allowed.example.local"]);

app.get("/preview-safe", async (req, res) => {
  let parsed;
  try {
    parsed = new URL(req.query.url);
  } catch {
    return res.status(400).send("Invalid URL");
  }
  if (parsed.protocol !== "https:") {
    return res.status(400).send("Scheme not allowed");
  }
  if (parsed.username || parsed.password) {
    return res.status(400).send("User information not allowed");
  }
  if (!ALLOWED_HOSTS.has(parsed.hostname.toLowerCase())) {
    return res.status(400).send("Host not allowed");
  }
  if (parsed.port && parsed.port !== "443") {
    return res.status(400).send("Port not allowed");
  }
  const canonical = `https://${parsed.hostname}/${parsed.pathname.replace(/^\/+/, "")}`;
  const data = await fetch(canonical, { redirect: "manual" });
  res.send(await data.text());
});
```

The safe handler uses the WHATWG `URL` object for both validation and connection. It rejects user information, restricts scheme and port, and rebuilds a canonical URL. Dependencies are Node.js 20 or later and Express.

### Testing method

1. In the lab, create a list of URL strings that are equivalent but encoded differently.
2. Submit each string to the vulnerable endpoint and to the corrected endpoint.
3. Confirm that the vulnerable endpoint accepts some strings whose parsed host is not allowed.
4. Confirm that the corrected endpoint rejects all of them consistently.
5. Label outputs as illustrative. Do not test against public hosts.

## 5. Advanced topics

### Cross-language consistency

A distributed system may validate in one language and connect in another. To avoid differentials, define a small canonical destination format, such as an allowlist key that maps to a fixed URL. This removes the URL string from the trust path entirely.

### Normalization at the edge

An outbound proxy can normalize URLs using one implementation and apply a single policy. Centralizing parsing reduces the number of interpretations. The trade-off is that the proxy must support every scheme the application uses.

### Research context

Parser differentials are a recurring theme in web security. They appear in request smuggling, host header handling, and URL validation. The general lesson is that security decisions must be made on the same data representation that drives the action.

### Limitations of allowlists

An allowlist of hostnames still permits redirects if the client follows them. It also permits DNS answers that change after validation. Combine parsing controls with address checks in [[IP-Address-Validation]] and with rebinding defenses in [[DNS-Rebinding]].

> [!note]+ Related notes
>
> Overview in [[SSRF-Fundamentals]], address validation in [[IP-Address-Validation]], rebinding in [[DNS-Rebinding]], and layered defense in [[SSRF-Prevention-and-Detection]].

### Worked parsing examples (illustrative)

The following table shows how a structured parse differs from a raw string check. The values are harmless lab examples. No connection is made to any real host.

| Input string | Parsed scheme | Parsed host | Why a raw check fails |
|---|---|---|---|
| `https://allowed.example.local@other.example.local/x` | https | other.example.local | The allowed text appears before the `@`, not in the host |
| `https://allowed.example.local.evil.local/x` | https | allowed.example.local.evil.local | A suffix check on the allowed name passes |
| `https://allowed.example.local%2eevil.local/x` | https | depends on library | Percent decoding changes the host |
| `https:allowed.example.local/x` | https | empty or relative | Missing authority is handled differently by libraries |
| `HTTPS://ALLOWED.EXAMPLE.LOCAL/x` | https | allowed.example.local | Case differences break exact string comparison |

The lesson is not that one row is exploitable in every library. The lesson is that raw strings do not identify destinations. Only a parsed structure does, and even that structure must come from the same parser the client uses.

### Authorities, user information, and ports

The authority component is the part between the scheme and the path. It may contain user information followed by `@`, then a host, then an optional port. Many applications reject user information entirely because legitimate URLs for a fetch feature rarely need it. This single rule removes a whole class of confusion about which part is the host.

Ports deserve explicit handling. A destination on a non-standard port is often a signal of internal service access. An allowlist should name the exact port or reject all ports except the default for the scheme. A validator that ignores the port approves a host on any port, including internal administration ports.

IPv6 hosts are written inside square brackets in a URL. A parser exposes the host without the brackets in some libraries and with them in others. Code that strips brackets should do so only after parsing, and should validate the resulting literal with an address library as described in [[IP-Address-Validation]].

### Normalization strategy

A robust normalization sequence is:

1. Parse the raw value once with the library used by the HTTP client.
2. Reject user information, unexpected schemes, and unexpected ports.
3. Compare the host case-insensitively against an exact allowlist.
4. Reject values that are IP literals unless the feature is designed for them.
5. Rebuild a fresh URL from the validated components.
6. Pass the rebuilt string to the client with redirects disabled.

Rebuilding matters because the original string may contain characters that the parser tolerated but that a second parser would interpret differently. A fresh string has one interpretation.

### Common mistakes

- Checking `startswith("https://")` and assuming the scheme is safe. An attacker can use a hostname that contains that text.
- Using a regular expression to extract the host. A regular expression rarely covers every valid authority form.
- Validating the decoded value and then passing the original encoded value to the client.
- Comparing hostnames case-sensitively after a library has lowercased them.
- Allowing a port without checking it.
- Forgetting that a redirect creates a second URL that must be parsed again.
- Assuming the browser's URL parser and the server's parser behave identically. The WHATWG model used by browsers is more aggressive at normalization than RFC 3986 style parsers.

### Testing parser agreement

Build a small lab harness that feeds the same list of strings to every parser in the stack. Record the scheme, host, and port each one reports. Any disagreement is either rejected at the boundary or resolved by canonicalization. Keep this harness as a regression test and run it after every dependency update. Parser behaviour changes between versions, and a safe application can become unsafe through an upgrade alone.

> [!note]+ Related notes
>
> Address forms in [[IP-Address-Validation]], resolution timing in [[DNS-Rebinding]], differential testing in [[Parser-Differential-Behavior]], and the full defense in [[SSRF-Prevention-and-Detection]].

### Historical background of URL parsing standards

The generic URI syntax was standardised to give one grammar for identifiers on the web. Browsers later developed a more aggressive normalization model suited to user-facing addresses. Server libraries differ in which model they follow. That difference is the source of many parser differentials.

Security guidance initially recommended prefix checks on URL strings. Those checks failed because the authority component can contain user information and because encodings change interpretation. The current guidance is to parse with one trusted library, inspect the structured result, and rebuild a canonical URL from validated parts before connecting.

### Worked lab exercise for parser agreement

A learner feeds a list of equivalent URL strings to a Python parser and a JavaScript URL parser. The list includes mixed case schemes, encoded dots, user information, unusual separators, and explicit ports. The learner records the host and port each parser reports and marks disagreements.

A Django view and an Express.js route then validate URLs with their respective parsers and rebuild canonical strings before fetching. The learner confirms that both reject strings whose parsed host is not allowed. A redirect case is added and confirmed to stop. All destinations are local lab values and output is labelled illustrative.

### Operational guidance

Use one parser for validation and connection. Reject user information in the authority. Restrict scheme and port explicitly. Compare hosts case-insensitively against an exact allowlist. Rebuild the URL from validated parts rather than passing the original string. Keep a regression corpus of ambiguous URLs and run it after library upgrades.

### Trade-offs

Canonical rebuilding may discard query parameters that a feature needs. Preserve them only after parsing them as data with their own validation. Strict rejection of unusual URLs may break legacy clients. Measure before enforcing and document the accepted form.

### Residual risk and review cadence

Parser behaviour changes between library versions. A canonicalization routine that works today may accept a new form tomorrow. Re-run the ambiguous URL corpus after every upgrade and add any newly discovered form to the corpus.

Review redirect handling at the same time. A policy that stops redirects is simple; a policy that follows them must revalidate every hop. Confirm which policy the application uses and that it matches the design decision.

## References

- [RFC 3986: Uniform Resource Identifier Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986) — IETF. Accessed 2026-11-26.
- [WHATWG URL Standard](https://url.spec.whatwg.org/) — WHATWG. Accessed 2026-11-26.
- [Python urllib.parse documentation](https://docs.python.org/3/library/urllib.parse.html) — Python Software Foundation. Accessed 2026-11-26.
- [Node.js URL documentation](https://nodejs.org/api/url.html) — Node.js contributors. Accessed 2026-11-26.
- [MDN Web Docs: URL API](https://developer.mozilla.org/en-US/docs/Web/API/URL) — Mozilla. Accessed 2026-11-26.
- [OWASP Server-Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: SSRF with bypasses](https://portswigger.net/web-security/ssrf) — PortSwigger. Accessed 2026-11-26.
- [CWE-918: Server-Side Request Forgery](https://cwe.mitre.org/data/definitions/918.html) — MITRE. Accessed 2026-11-26.
