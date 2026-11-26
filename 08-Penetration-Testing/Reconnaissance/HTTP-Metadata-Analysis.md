---
title: HTTP Metadata Analysis
aliases:
  - HTTP Header Analysis
  - Web Response Metadata Recon
tags:
  - penetration-testing
  - reconnaissance
  - http
  - fingerprinting
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Concepts
difficulty: intermediate
---

# HTTP Metadata Analysis

> [!info]+ Key idea
>
> HTTP responses carry metadata in status lines, headers, cookies, and certificates. A tester reads these fields as clues about software and routing, then confirms them against independent evidence.

> [!warning]+ Authorization boundary
>
> Request pages only from owned hosts or targets in scope. A request creates a log entry. Do not follow a redirect into an out-of-scope domain and do not copy session values or personal data into evidence.

---

## 1. Fundamentals

Metadata is data about data. In an HTTP response, metadata appears in the status line and the headers. It may name the server software, the runtime, the framework, the content type, and the routing behavior. The response body is the content. The metadata describes how the content was delivered.

A tester reads metadata because it reveals technology and configuration without access to the host. A header may name a web server product. A cookie name may identify an application framework. A location header may reveal a route pattern. A cache header may reveal a content delivery configuration. Each item is a clue.

Why does this matter in reconnaissance? Because technology facts guide later validation. A tester who knows the product family can prepare relevant enumeration. A tester who detects a content delivery network avoids treating the edge address as the origin. A tester who sees a security header can note whether the application has basic protections.

Metadata is active collection. A request to a web server creates an access log entry with an address, a timestamp, a path, and a user agent. A tester keeps request volume low and stays inside the scope. A tester uses an owned host for practice.

A single header is weak evidence. Server headers are often changed. Cookie names can be customised. Error pages can be replaced. A tester combines multiple signals and states a confidence level. [[Technology-Fingerprinting-Recon]] covers the wider fingerprinting method.

The tools are covered elsewhere. [[curl-for-Reconnaissance]] explains the request tool. [[openssl-for-Certificate-Inspection]] explains certificate reading. Full HyperText Transfer Protocol internals belong to `01-Networking-Fundamentals/`. This note focuses on interpretation.

---

## 2. Core theory

An HTTP response has three parts that carry metadata.

1. The status line holds the protocol version, a status code, and a reason phrase.
2. The header fields hold name and value pairs about the response.
3. The TLS layer holds a certificate with subject, issuer, and validity fields.

Status codes group into classes. A two hundred series code means success. A three hundred series code means redirection. A four hundred series code means a client error. A five hundred series code means a server error. A tester records the exact code. A redirection is especially useful because the location header reveals a target.

Header fields have defined meanings. A content type field states the media type. A server field may name the server product. A location field states a redirect target. A set cookie field sets a cookie. A cache control field states caching rules. A strict transport security field states a policy for secure connections. A tester reads the value and the name.

Security headers carry policy. A content security policy restricts resource loading. A frame options header restricts framing. A referrer policy controls referrer data. A permissions policy restricts browser features. A tester records presence and value. A missing header is an observation, not proof of a weakness.

Cookies reveal framework hints. Many frameworks use a default session cookie name. A cookie may carry flags such as secure and HTTP only. A tester records the name and the flags. A tester does not record the session value.

TLS metadata reveals certificate details. The subject alternative name field lists the names covered. The issuer names the certificate authority. The validity window states the dates. A tester reads these fields with a certificate tool.

Content delivery networks change interpretation. An edge server may add its own headers. A certificate may belong to the edge provider. A tester checks for multiple signals before attributing a header to the origin.

```mermaid
flowchart TD
  A["HTTP response"] --> B["Read status line"]
  B --> C["Read header names and values"]
  C --> D["Read cookie names and flags"]
  D --> E["Read TLS certificate fields"]
  E --> F["Check second source"]
  F --> G["State clue with confidence"]
```

The diagram shows the reading order. A tester examines every layer before stating a conclusion.

---

## 3. Technical internals

The status line uses a version such as HTTP/1.1 or HTTP/2. A tester records it. A version alone does not identify a product.

Response headers are case insensitive in meaning. A tester records the exact spelling but compares names without case. Multiple headers with the same name may appear. A tester records every occurrence. A comma separated value may hold several entries.

A redirect response has a location header and a status such as a permanent or temporary redirect. A tester reads the target before following it. A target on a different host is a scope boundary. A relative target stays on the same host. A tester records both forms.

Cache headers reveal infrastructure. A cache control field may include a maximum age. An age field may show how long a response has been cached. An via header may name an intermediate proxy. An x cache header may name a cache service. A tester records these as infrastructure clues.

Cookie attributes matter. A secure attribute means the browser sends the cookie only over secure connections. An HTTP only attribute blocks script access. A same site attribute restricts cross site sending. A tester records attributes without values. A session value is never stored in evidence.

TLS negotiation details include the protocol version and the cipher suite. A tester reads these as configuration clues. A single handshake does not prove that older versions are disabled, because negotiation depends on the client. A tester states the observed version only.

Certificate parsing yields the subject, the issuer, the serial number, and the validity window. A tester reads subject alternative names for DNS entries. A wildcard entry is recorded literally. A tester does not expand it.

Error responses may reveal a framework. A default error page may include a product name or a stack trace. A tester triggers errors only in a lab or an authorized target. A tester does not send malformed requests at volume.

```mermaid
flowchart TD
  A["Set-Cookie header"] --> B["Extract name"]
  B --> C["Extract flags"]
  C --> D["Compare with framework patterns"]
  D --> E["Medium strength clue"]
  A --> F["Ignore value"]
```

The diagram shows cookie handling. The value is ignored. The name and flags become a clue.

Data minimization applies to metadata. A tester stores header names and values that support a claim. A tester does not store tracking identifiers or personal data. A tester may store a full header set as raw evidence if the scope allows it.

---

## 4. Practical implementation

Use an owned web host. The workflow reads metadata and states a clue with confidence.

1. Confirm the host is in scope.
2. Send a request and capture the status line and headers.
3. Record cookie names and attributes without values.
4. Read the certificate from the owned host.
5. Check DNS aliases for a provider signal.
6. Compare signals and assign a confidence level.
7. Store raw responses and a short claim.

```bash
# Read headers from an owned host.
curl -sS -I https://lab.example.test

# Read a single header for clarity.
curl -sS -I https://lab.example.test | findstr /i "server location set-cookie"

# Inspect the certificate from the owned host.
openssl s_client -connect lab.example.test:443 -servername lab.example.test </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

The first command prints all headers. The second filters three header names on Windows. The third reads the certificate. Each targets an owned host. The third opens a connection, so it is active.

Expected output includes a status line, header lines, and certificate fields. A tester records exact values and the observation time. A tester does not invent missing headers.

Interpretation is weighted. A distinctive cookie prefix carries more weight than a generic server header. A product specific asset path is strong. A provider name in a DNS alias is strong for hosting. A tester states the strength beside each clue.

Common errors include reading an edge header as an origin header, claiming a version from a cipher, and storing a session value. Record each error and lower confidence.

Limitations include header rewriting, custom pages, and shared infrastructure. A tester states that metadata yields clues, not certainty.

Defensive relevance is practical. An organisation can remove revealing headers, set security headers, and customise error pages. These steps reduce signal quality. Patching remains the primary control.

---

## 5. Advanced practice

Enterprise metadata analysis runs across many hosts. A script collects headers and certificate fields for every in-scope web asset. It writes one row per host. A tester reviews the rows for patterns, such as a common framework across many subdomains. A pattern suggests a shared platform or a standard build.

Change detection is valuable. A new header may indicate a deployment. A changed certificate issuer may indicate a provider migration. A tester compares runs and reviews differences. [[Reconnaissance-Automation]] describes the pipeline.

Correlation strengthens claims. A cookie name, a job advert, and a certificate name that all point to the same product form a strong chain. [[Reconnaissance-Data-Correlation]] explains scoring. A conflict often indicates a reverse proxy. A tester records it.

Security header review supports recommendations. A tester notes whether a content security policy is present. A tester does not assign severity here. `05-Vulnerability-Analysis/` covers rating. A tester can recommend headers as hardening.

Content delivery detection matters. A tester reads aliases, certificate issuer, and via headers together. If all three point to an edge provider, the tester avoids attributing the address to the origin. A tester records the edge as a dependency.

Trade-offs involve request count and depth. One request reveals common headers. Several paths may reveal more. A tester keeps requests low during reconnaissance. Deeper testing belongs to `07-Web-Security/`.

> [!important]+ Clue rule
>
> State the signal and its source before naming a product. A conclusion without signals cannot be reviewed.

---

## Extended discussion: what a header does not tell you

A header is a statement made by a server. The server operator controls that statement. A tester therefore treats every header as a claim that may be true, false, or incomplete.

A server header may name a product that is no longer used. A reverse proxy may replace it with a generic value. A framework may add a header even when the underlying runtime changed. A tester records the header as observed and does not treat it as a final answer.

A missing header is equally ambiguous. The absence of a security header may mean the application does not set it. It may also mean an edge device strips it. A tester avoids claiming a weakness from absence alone. A tester verifies with a second request and a second source.

Certificate fields are stronger than headers because they are signed by a certificate authority. Even so, a certificate proves binding between a name and a key. It does not prove which software serves the name. A tester keeps the two facts separate.

Cache headers reveal infrastructure but not topology. A cache control value may come from an origin or an edge. A tester needs DNS aliases and certificate issuer data to decide. A tester states what is known and stops there.

The disciplined approach produces short, precise claims. A claim names the observed field, the source, the time, and the confidence. A claim does not fill gaps with guesses. A claim that says the evidence is insufficient is useful because it creates a requirement for the next pass.

---

## Guided lab exercise

The objective is to analyse HTTP metadata for an owned host. Prerequisites are a lab web host, `curl`, and `openssl`. Store raw responses in a lab folder.

Follow these steps. First, request the headers. Second, record the status line and every header name. Third, record cookie names and flags without values. Fourth, fetch the certificate fields. Fifth, query DNS aliases. Sixth, assign a strength to each signal. Seventh, write one paragraph stating a product family clue with confidence. Eighth, write a second paragraph listing contradictions.

Expected observations include generic headers, a session cookie, certificate fields, and possibly an alias. Signals may conflict. All outcomes are normal.

Interpretation stays at clue level. State the signal before the conclusion. Do not name an exact version without a version string. Do not store session values.

Cleanup is read-only. Delete the lab folder after the claim is stored. Restore nothing.

## Depth checkpoints

At the fundamentals level, the reader should be able to name three sources of metadata. At the core theory level, the reader should be able to describe the reading order. At the internals level, the reader should be able to read a redirect, a cookie attribute, and a certificate field. At the practical level, the reader should be able to collect metadata from an owned host. At the advanced level, the reader should be able to detect an edge provider and avoid misattribution.

## Field reference

### What this note is for

HTTP metadata analysis supports one part of reconnaissance: read clues carried by status lines, headers, cookies, and certificates. The tester applies it to owned web hosts and hosts named in the scope document. It does not replace authorization, verification, or judgement. It produces observations that enter the evidence store with a source and a date. An observation is a record of what a source returned. A claim is an interpretation of that record. Keep the two apart.

### Sources and dependencies

The useful sources are HTTP responses, TLS certificates, and DNS aliases. Each source has an operator and a policy. Record the operator beside an observation. Where a source requires an account, use an assessment account and keep keys out of the evidence store. Where a source is derived, label it as derived. A derived source repeats data published elsewhere. It is useful for breadth but weak for confirmation. A source that requires a key should be enabled only when the engagement needs it. Record which sources were enabled during a run.

### Standard procedure

The procedure has six steps. First, confirm the host is in scope. Second, capture the status line and headers. Third, record cookie names and flags without values. Fourth, read certificate fields. Fifth, check DNS aliases for a provider signal. Sixth, state a weighted clue with confidence. Keep raw responses. Write a claim after the observation, not before it. If a step fails, record the failure and continue with another source. Do not turn a failed step into a negative claim. A negative claim needs a successful query that returned an empty or negative answer. An error is not an empty answer.

### Reading the output

An observation has several layers. The first layer is the raw response, which is stored unchanged. The second layer is the parsed field, such as a status code, a header name, a cookie name, and a certificate field. The third layer is the claim, which states what the field supports. The fourth layer is the confidence level. A tester who skips a layer loses the ability to review the claim later. A claim must fit the evidence. A name in a log is an issuance claim. A name in DNS is a resolution claim. They are not the same claim. A value in a header is a claim made by a server. A value in a signed certificate is a stronger claim. State which kind supports the sentence.

### Error handling

Errors fall into groups. an edge header can mislead, a missing header is ambiguous, a value may be changed by a proxy, and a redirect may leave scope. A rate limit response means the source asked for a slower pace. Stop the run. A timeout means no response arrived in time. Repeat once through a different resolver or endpoint and record both attempts. A refusal means the server declined the request. Record it. A parse error means the format changed. Keep the raw response and adjust the parser. None of these errors proves that a target asset is absent. A tester writes a limitation, not a negative finding.

### Limits

Every method has limits. header rewriting, custom error pages, and shared infrastructure. State the limit in the working note. A statement that sounds complete but is not is worse than a statement with a clear gap. A reader of the report should be able to see where the evidence ends. A limited observation is still useful. It becomes one piece of a larger picture when another source confirms it.

### Defensive application

The same method helps a defender. set security headers, remove revealing values, and customise error pages. A defensive team can repeat the observation on its own assets and compare the result with the official inventory. Differences reveal shadow assets and stale records. A tester can recommend that repetition as a remediation item. The recommendation stays general. It does not depend on an unauthorised action. The defender sees the same public data an adversary sees and can act on it first.

### Self-check

A reader should be able to answer five questions. What question does HTTP metadata analysis answer? Which sources supply the evidence? Which step in the procedure produces the raw response? Which error would stop the run? Which limit must be stated in the report? A reader who can answer these is ready to use the method in an authorised lab. A reader who cannot should return to the fundamentals section before continuing.

### Cross reference

See [[Technology-Fingerprinting-Recon]] and [[curl-for-Reconnaissance]].

## Common mistakes

- Claiming a version from a generic header.
- Treating a missing header as a confirmed weakness.
- Storing session values in evidence.
- Following a redirect out of scope.
- Ignoring DNS aliases that indicate a provider.

## Defensive perspective

Set security headers consistently. Remove or genericise revealing headers. Customise error pages. Review certificate fields for accuracy. Avoid publishing technology names in public material. These steps reduce the clues available to an adversary.

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — RFC Editor. June 2022. Accessed 2026-11-26.
- [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) — RFC Editor. April 2011. Accessed 2026-11-26.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — RFC Editor. August 2018. Accessed 2026-11-26.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280) — RFC Editor. May 2008. Accessed 2026-11-26.
- [curl manual page](https://curl.se/docs/manpage.html) — curl project. Current documentation. Accessed 2026-11-26.
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) — OWASP. Current documentation. Accessed 2026-11-26.
